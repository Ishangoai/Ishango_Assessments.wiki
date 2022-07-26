## Resources
Followed steps outlined in this excellent video: https://www.youtube.com/watch?v=4ssigWmExak&ab_channel=LearnGoogleSpreadsheets

## Base64 encoding/decoding
Credentials for service user are stored in a `JSON` file. In order to pass as environment variable in github, encode as base64.
* Encoding locally for github secrets: 
  * `f = open('creds.json')`
  * `data = json.load(f)`
  * convert to string `s = json.dumps(data)`
  * encode as base64: `b64 = base64.b64encode(s.encode('utf-8'))`
* Decoding in repo:
  * `b64 = os.environ['SHEETS_API_CREDENTIALS_B64']`
  * `decodedBytes = base64.b64decode(b64[1:-1])`
  * `decodedStr = decodedBytes.decode("ascii")`
  * `json_str = json.loads(decodedStr)`
