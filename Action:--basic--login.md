# Basic: Login
Authenticates the user into Zirbana using credentials submitted and returns a JWT token to communicate further.

### Parameters
#### [ GET ]
`username: string`  
Username of the user as in credentials submitted.

`password: string`  
Hashed password of the user as in credentials submitted.

### Returns
`jwt: string`  
JWT-format authentication token used to further communicate with the API.

`data: UserBasicInfo`  
Basic user profile data sufficient for application regular usage, use /basic/userProfile to get further information.

### Throws
`401/ERR_CREDENTIALS_INVALID`  
Indicates invalid credentials submitted by the user.

`409/ERR_OBJECT_INACTIVE`  
Indicates that the requested user cannot be log on because it's rather locked or inactive.