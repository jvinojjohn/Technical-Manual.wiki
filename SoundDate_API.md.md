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

