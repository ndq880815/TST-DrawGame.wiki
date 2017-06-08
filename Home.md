## Query Draw result by usercode API

### URL: 
**POST** _onfanpai.tingmimi.net/tst_inquiry.ashx_ 

**Parameters：** _tstcode_

### Result
**Json example:** {"result":"true","jsonResponse":"2|2017/5/31 23:42:48"} 

**Explaination:** _result_ means whether got prize or not; _jsonResponse_ wraps the fields as "_prize level|draw datetime_", fields are separated by vertical line， |. 