## การสร้าง API จาก Library gin

ไฟล์ที่เกี่ยวข้องกับการสร้าง API จาก Library gin อยู่ใน folder `holiday/route` และ `holiday/main`

อยู่ใน `src/holiday/route/route.go`

```
func NewRoute(api apiLibrary.Api) *gin.Engine {
	route := gin.Default()
	route.POST("/v1/holiday", api.HolidayHandler)
	return route
}
```

อยู่ใน `src/holiday/main/main.go`

```
func main() {
   ...
   ...
        route := route.NewRoute(api)
	route.Run(":" + config.Port)
}
```


## การอ่าน Configuration จาก file config
เริ่มแรกจากต้องสร้าง file config environment แต่ละ environment ขึ้นมาก่อน จาก folder configs เช่น `development.json`

อยู่ใน `/configs/development.json`

```
{
    "holidayWebServiceURL" : "http://www.holidaywebservice.com/HolidayService_v2/HolidayService2.asmx?wsdl",
    "timeoutDuration" : 30,
    "port": "3000",
    "mongoURL" : "mongodb://localhost:27017"
}
```

อยู่ใน `/src/holiday/config/config.go`

```
type Config struct {
	HolidayWebServiceURL string        `json:"holidayWebServiceURL"`
	TimeoutDuration      time.Duration `json:"timeoutDuration"`
	Port                 string        `json:"port"`
	MongoURL             string        `json:"mongoURL"`
}

func Configuration() (Config, error) {
	var config Config
	var environment string

	if os.Getenv("ENV") == "" {
		environment = "development"
	}

	configFile, err := ioutil.ReadFile("./configs/" + environment + ".json")
	if err != nil {
		return config, err
	}

	err = json.Unmarshal(configFile, &config)
	if err != nil {
		return config, err
	}

	if os.Getenv("TIMEOUT") != "" {
		config.TimeoutDuration, _ = time.ParseDuration(os.Getenv("TIMEOUT"))
	}

	if os.Getenv("PORT") != "" {
		config.Port = os.Getenv("PORT")
	}

	holidayWebserviceURL := os.Getenv("HOLIDAY_WEBSERVICE_URL")
	if holidayWebserviceURL != "" {
		config.HolidayWebServiceURL = holidayWebserviceURL
	}

	return config, nil
}

```

อยู่ใน `src/holiday/main/main.go`

```
func main() {
	config, err := configuration.Configuration()
	if err != nil {
		fmt.Println(err)
		return
	}
}
```

## การเชื่อมกับฐานข้อมูล(Mongo Database)

อยู่ใน `src/holiday/main/main.go`

```
func main() {
        DBConnection, err := mgo.Dial(config.MongoURL)
	if err != nil {
		fmt.Printf("Can not connect database")
		return
	}
	defer DBConnection.Close()
}
```

## การเก็บ log ลงในฐานข้อมูล(Mongo Database)

อยู่ใน `src/holiday/log/logger.go`

```
type LoggerMongo struct {
	Session *mgo.Session
}

func (l LoggerMongo) InsertLogs(levelLog, description string, status int) bool {
	fmt.Printf("insert success")
	logs := Logs{
		CreatedTime: time.Now(),
		LevelLog:    levelLog,
		Description: description,
		Status:      status,
	}
	err := l.Session.DB("holidayservice").C("logs").Insert(&logs)
	if err != nil {
		return true
	}
	return false
}

```

อยู่ใน `src/holiday/main/main.go`

```
func main() {
       logger := log.LoggerMongo{
	       Session: DBConnection,
	}
}
```

## การแปลงจาก JSON เป็น XML
เนื่องจากรับ request เป็น JSON จะต้องแปลงให้เป็น XML 
จะต้องกำหนด key ของ JSON ที่รับมาว่ามี key อะไรบ้างลงใน `type Holiday struct` และเนื่องจากข้อมูลใน JSON มีการเก็บเป็น Array จึงสร้าง `type HolidayInfo struct` เพื่อเก็บ data JSON เป็น Array

อยู่ใน `src/holiday/api/holiday.go` ส่วนนี้คือส่วนที่เรารับ request JSON และแปลงจาก JSON เข้าสู่ struct ชื่อ `CountryCodeInfo`

```
func (api Api) HolidayHandler(c *gin.Context) {
	var countryCodeInfo model.CountryCodeInfo
	err := c.Bind(&countryCodeInfo)
	if err != nil {
		c.JSON(http.StatusBadRequest, err.Error())
		return
	}
	holidays, err := api.HolidayService.SendToHolidayWebService(countryCodeInfo)
}
```

อยู่ใน `src/holiday/model/model.go` จะเป็นส่วนที่เตรียมข้อมูลที่จะแปลงเป็น XML

```
type HolidayInfo struct {
	Holidays []Holiday `json:"holidays"`
}

type Holiday struct {
	Code        string `json:"code"`
	Description string `json:"description"`
}
type HolidayAvailableMessage struct {
	XMLName     xml.Name `xml:"soapenv:Envelope"`
	CountryCode string   `xml:"soapenv:Body>hs:GetHolidaysAvailable>hs:countryCode"`
	Namespace   string   `xml:"xmlns:soapenv,attr"`
	NamespaceHs string   `xml:"xmlns:hs,attr"`
}
type CountryCodeInfo struct {
	CountryCode string `json:"countryCode"`
}

func (countryCode CountryCodeInfo) ToHolidayAvailableMessage() HolidayAvailableMessage {
	return HolidayAvailableMessage{
		Namespace:   "http://schemas.xmlsoap.org/soap/envelope/",
		NamespaceHs: "http://www.holidaywebservice.com/HolidayService_v2/",
		CountryCode: countryCode.CountryCode,
	}
}
```

อยู่ใน `src/holiday/service/service.go` ส่วนนี้เป็นการแปลงจาก struct `CountryCodeInfo` เป็น XML

```
func (hs HolidayService) SendToHolidayWebService(countryCodeInfo model.CountryCodeInfo) (model.HolidayInfo, error) {
	XML, err := xml.Marshal(message)
	if err != nil {
		hs.Logger.Error(err.Error())
		return model.HolidayInfo{}, err
	}
}
```


## การแปลงจาก XML เป็น JSON
เนื่องจากรับ response เป็น XML จะต้องแปลงให้เป็น JSON
จะต้องกำหนด key ของ XML ที่รับมาว่ามี key อะไรบ้างลงใน `type HolidayCode struct` และเนื่องจากข้อมูลใน XML มีการเก็บเป็น Array จึงสร้าง `type HolidaysAvailableResult struct` เพื่อเก็บ data XML เป็น Array

อยู่ใน `src/holiday/service/service.go` ส่วนนี้เป็นการรับ response ที่เป็น XML เข้ามา map กับ struct `HolidaysAvailableResult` ที่สร้างไว้ 

```
func (hs HolidayService) SendToHolidayWebService(countryCodeInfo model.CountryCodeInfo) (model.HolidayInfo, error) {
	var holidaysAvailableResult model.HolidaysAvailableResult

	data, _ := ioutil.ReadAll(response.Body)
	xml.Unmarshal(data, &holidaysAvailableResult)
	return holidaysAvailableResult.ToHolidayInfo(), nil

}
```

อยู่ใน `src/holiday/model/modelXML.go` จะเป็นส่วนที่เตรียมข้อมูลที่จะแปลงเป็น JSON

```
type HolidaysAvailableResult struct {
	XMLName     xml.Name      `xml:"Envelope"`
	HolidayCode []HolidayCode `xml:"Body>GetHolidaysAvailableResponse>GetHolidaysAvailableResult>HolidayCode"`
}

type HolidayCode struct {
	Code        string `xml:"Code"`
	Description string `xml:"Description"`
}

func (har HolidaysAvailableResult) ToHolidayInfo() HolidayInfo {
	holiday := make([]Holiday, len(har.HolidayCode))
	for index := range har.HolidayCode {
		holiday[index] = Holiday{
			Code:        har.HolidayCode[index].Code,
			Description: har.HolidayCode[index].Description,
		}
	}
	return HolidayInfo{
		Holidays: holiday,
	}
}
```

อยู่ใน `src/holiday/api/holiday.go` ส่วนนี้เป็นการแปลง struct `ToHolidayInfo` ให้เป็น JSON

```
func (api Api) HolidayHandler(c *gin.Context) {
	holidays, err := api.HolidayService.SendToHolidayWebService(countryCodeInfo)
	if err != nil {
		c.JSON(http.StatusInternalServerError, err.Error())
		return
	}

	c.JSON(http.StatusOK, holidays)
}
```


## การนับเวลา Request กับ Response ของการเรียก API
ในส่วนนี้เป็นการแนบเวลาไปกับ Request จากนั้นเริ่มนับเวลาในการ Response กลับ

อยู่ใน `src/holiday/service/service.go`

```
func (hs HolidayService) SendToHolidayWebService(countryCodeInfo model.CountryCodeInfo) (model.HolidayInfo, error) {
	message := countryCodeInfo.ToHolidayAvailableMessage()
	ctx, _ := context.WithTimeout(context.Background(), hs.TimeoutDuration)
	XML, err := xml.Marshal(message)
	if err != nil {
		hs.Logger.Error(err.Error())
		return model.HolidayInfo{}, err
	}
	request, _ := http.NewRequest("POST", hs.HolidayWebServiceURL, bytes.NewBuffer(XML))
	request.Header.Set("Content-Type", "text/xml")
	request = request.WithContext(ctx)
	response, err := http.DefaultClient.Do(request)
	if err != nil {
		hs.Logger.Error(err.Error())
		return model.HolidayInfo{}, err
	}
	var holidaysAvailableResult model.HolidaysAvailableResult

	data, _ := ioutil.ReadAll(response.Body)
	xml.Unmarshal(data, &holidaysAvailableResult)
	hs.Logger.Info("SUCCESS")
	return holidaysAvailableResult.ToHolidayInfo(), nil

}
```

คำสั่งนี้จะเป็นการกำหนดเวลาที่จะแนบไปกับ request 

`ctx, _ := context.WithTimeout(context.Background(), hs.TimeoutDuration)` 

คำสั่งนี้เป็นการแนบเวลาไปกับ request

`request = request.WithContext(ctx)`

คำสั่งนี้เป็นการเริ่มนับเวลาในการ response กลับ

`response, err := http.DefaultClient.Do(request)`