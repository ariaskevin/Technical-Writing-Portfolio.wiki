# Upload a sound file
Uploads a sound file for a user's profile.
## URL
```
POST https://api.sounddate.com/profile/sound
```
## Headers

| Header Name | Description | Required | Values |
| --- | --- | --- | --- |
| **Bearer** | Access token | Required | See Authorization section |
| Content Type | The format of the sound file to upload | Optional | audio/mpeg or audio/x-wav. Default is audio/mpeg. |
| Accept | The format of the returned data | Optional | application/xml or application/JSON. Default is application/JSON. |

## POST or PUT Body
The sound file.  
**Note:** The sound file must be five minutes or shorter.

## Sample Request
```
POST https://api.sounddate.com/profile/sound

Bearer: {access token}
Content-Type: audio/mpeg
Accept: application/JSON

{sound file}
```
## Response
| Element | Description | Type | Notes |
| --- | --- | --- | --- |
| **ID** | The ID of the new sound file | integer | - |
| **length** | The length of the sound file | float | Length in seconds. |
## Sample Reponse
```
{
"id": 3543,
"length": 19.8
}
```