Accepts videos and provides information about encoding process.

# POST
Uploads video for encoding.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/videos
Content-Type | multipart/form-data
Body | [Video File Upload](Video File Upload Model)

### Response
HTTP | Value
:-- | :--
Status Code | <ul><li>201</li><li>400</li><li>401</li><li>403</li><li>404</li><li>409</li><li>413</li></ul>
Location | Video info URI
