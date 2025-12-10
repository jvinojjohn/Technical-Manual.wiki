# API Documentation: SoundDate Profile Audio
**Base URL:** `https://api.sounddate.com`

## 1. Uploading a Sound File
Uploads a sound file to the User Profile.

* **URL:** `/profile/sound`
* **Method:** `POST`
* **Auth:** Required (Bearer Token)

### Headers
| Header Name | Required | Value | Description |
| :--- | :--- | :--- | :--- |
| `Authorization` | Yes | `Bearer <token>` | The access token for the user session. |
| `Content-Type` | Yes | `audio/mpeg` | Supported: `audio/mpeg` (Default) or `audio/x-wav`. |
| `Accept` | No | `application/json` | format of the returned data. |

### Body Parameters
The request body must contain the raw binary sound file.
> **Note:** The sound file must be **5 minutes or shorter**.

### Sample Request
```http
POST /profile/sound HTTP/1.1
Host: api.sounddate.com
Authorization: Bearer <access_token>
Content-Type: audio/mpeg
Accept: application/json

[BINARY_SOUND_FILE_DATA]
```
### Response Elements
The following table lists the response elements:

| Element | Description | Type | Notes |
| :--- | :--- | :--- | :--- |
| **id** | The ID of the new sound file | integer | |
| **length** | The length of the sound file | float | Length is in seconds. |

### Sample Response
**JSON Response**

```json
{
  "id": 3543,
  "length": 19.8
}
```
## 2. Retrieving a List of Sound Files

[cite_start]**Description:** Retrieves a list of profile sound file URLs and their lengths for the specified user. [cite: 36]

### Resource Information
* [cite_start]**Method:** `GET` [cite: 38]
* [cite_start]**URL:** `https://api.sounddate.com/user/{user id}/profile/sound` [cite: 38]
* [cite_start]**Note:** `{user id}` is the ID of the user whose profile contains the sound files. [cite: 39]

### Query Parameters
[cite_start]The following table lists the query parameters: [cite: 41]

| Parameter | Description | Type | Required | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **sortOrder** | The order to return the sound file information. | String | Optional | Valid values: `mostRecent`, `earliest`, `shortest`, `longest`. Default is `mostRecent`. |

**Notes on Sort Order:**
* [cite_start]`mostRecent`: returns the most recent sound files to the earliest. [cite: 43]
* [cite_start]`earliest`: returns the earliest sound files to the most recent. [cite: 44]
* [cite_start]`shortest`: returns the shortest sound files to longest. [cite: 45]
* [cite_start]`longest`: returns the longest sound files to the shortest. [cite: 46]

### Headers
[cite_start]The following table lists the required headers: [cite: 47-48]

| Header Name | Description | Required | Values |
| :--- | :--- | :--- | :--- |
| **Bearer** | Access token | Required | See Authorization section |
| **Accept** | The format of the returned data | Optional | `application/xml` or `application/json`. Default is `application/json`. |

### Sample Request
```http
GET [https://api.sounddate.com/user/345354/profile/sound?sortOrder=shortest](https://api.sounddate.com/user/345354/profile/sound?sortOrder=shortest)
Bearer: {access token}
Accept: application/json
```

### Response Elements
The following table lists the response elements:

| Element | Description | Type | Notes |
| :--- | :--- | :--- | :--- |
| **soundFiles** | List of sound file information | Array | |
| **id** | The ID of the sound file | integer | |
| **url** | The URL of the sound file | string | |
| **length** | The length of the sound file | float | The length in seconds. |

### Sample Response
**JSON Response**

```json
{
  "soundFiles": [
    {
      "id": 23456,
      "url": "[https://api.sounddate.com/profile/sound/23456.mp3](https://api.sounddate.com/profile/sound/23456.mp3)",
      "length": 11.2
    },
    {
      "id": 24559,
      "url": "[https://api.sounddate.com/profile/sound/24559.mp3](https://api.sounddate.com/profile/sound/24559.mp3)",
      "length": 19.8
    }
  ]
}
```

