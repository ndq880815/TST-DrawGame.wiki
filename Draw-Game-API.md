## Query Draw result by usercode API

### URL: 
**POST** _http://onfanpai.tingmimi.net/tst_inquiry.ashx_ 

**Parameters：** _tstcode_

### JSON Response Result
**Got Prize Example:** {"result":"true","jsonResponse":"5|2017/5/31 18:57:14|18702770524|湖北省襄阳市樊城区团山镇陆寨村一组卫生室旁"}

**No Prize Example:** {"result":"false","jsonResponse":"0"}  

**Explaination:** _result_ means whether got prize or not; _jsonResponse_ wraps the fields as "_prize level|draw datetime_", fields are separated by vertical line， |. 