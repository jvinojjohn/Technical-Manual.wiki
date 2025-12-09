# API Documentation Sample
[cite_start]**Author:** Vinoj John [cite: 1, 2]

---

## Uploading a Sound File to the User Profile
[cite_start]**Description:** Uploads a sound file to the User Profile. [cite: 6]

### Resource Information
* [cite_start]**Method:** POST [cite: 13]
* [cite_start]**URL:** `https://api.sounddate.com/profile/sound` [cite: 13]

### Query Parameters
[cite_start]The following table lists the query parameters: [cite: 15]

| Parameter | Description | Type | Required | Notes |
| :--- | :--- | :--- | :--- | :--- |
| N/A | | | | |

### Headers
[cite_start]The following table lists the required headers: [cite: 17]

| Header Name | Description | Required | Values |
| :--- | :--- | :--- | :--- |
| **Bearer** | Access token | Required | See Authorization section |
| **Content-Type** | The format of the sound file to upload | Optional | `audio/mpeg` or `audio/x-wav`. Default is `audio/mpeg`. |
| **Accept** | The format of the returned data | Optional | `application/xml` or `application/json`. Default is `application/json`. |

### POST Body
* [cite_start]The sound file. [cite: 19]
* [cite_start]**Note:** The sound file must be 5 minutes or shorter. [cite: 20]

### Sample Request
```http
POST [https://api.sounddate.com/profile/sound](https://api.sounddate.com/profile/sound)
Bearer: {access token}
Content-Type: audio/mpeg
Accept: application/json

{sound file}
```

### Response
The following table lists the response elements:

| Element | Description | Type | Notes |
| :--- | :--- | :--- | :--- |
| **id** | The ID of the new sound file | integer | |
| **length** | The length of the sound file | float | Length is in seconds. |