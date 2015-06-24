Accepts video for encoding.

# POST
Uploads video for encoding.

### Request
HTTP | Value
:-- | :--
Method | POST
URL | /api/videos
Content-Type | multipart/form-data
Body | [Encode Video Model](Encode Video Model)

### Response
HTTP | Value
:-- | :--
Status Code | <ul><li>201</li><li>400</li><li>403</li><li>415</li></ul>
Body | [Encoding Model](Encoding Model)
