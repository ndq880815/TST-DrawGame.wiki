## Query Draw result by usercode API

### URL: 
**POST** _http://onfanpai.tingmimi.net/tst_inquiry.ashx_ 

**Parameters：** _tstcode_

### JSON Response Result
**Got Prize Example:** {"result":"true","jsonResponse":"2|2017/5/31 23:42:48"} 

**No Prize Example:** {"result":"false","jsonResponse":"0|0"}  

**Explaination:** _result_ means whether got prize or not; _jsonResponse_ wraps the fields as "_prize level|draw datetime_", fields are separated by vertical line， |. 