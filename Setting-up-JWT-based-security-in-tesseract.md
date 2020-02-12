To enable JWT-based security in tesseract here are the steps:

1. You must set the environment value `TESSERACT_JWT_SECRET`
2. By default all cubes will have a minimum authorization level of `0`. To require additional authorization, set `min_auth_level` on the Cube object, e.g.:

```xml
<Cube name="test" min_auth_level="2">
...
</Cube>
```
3. Once you set `TESSERACT_JWT_SECRET`, all client requests will need to have a valid token. A valid token will need to include the following claims:
```javascript
{ sub: "USER_ID", status: "valid", auth_level: k, exp: expiration_time}
```
where `k >=0` and `expiration_time` is the timestamp in the future when the token should expire. For making your own tokens, see https://jwt.io/ . Make sure that auth_level is an integer!

As an example in Node.js [you could use this library](https://github.com/auth0/node-jsonwebtoken) to generated tokens:

```javascript
let token = jwt.sign({sub: "userIdHere", status: 'valid', auth_level: 3}, 'CANON_TESSERACT_JWT_SECRET_GOES_HERE', { expiresIn: '15m' })
```


4. Pass the token along as `x-tesseract-jwt-token` either in URL query parameter or as a header. 
