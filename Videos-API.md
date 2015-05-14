Accepts videos and provides information about encoding process.

# POST
Uploads video for encoding.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/videos
Content-Type | multipart/form-data
File | Video file for encoding

### Response
HTTP | Value
:-- | :--
Status Code | <ul><li>201</li><li>400</li></ul>
Body | [Encoding Model](Encoding Model)
