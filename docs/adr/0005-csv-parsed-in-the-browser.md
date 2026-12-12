# The CSV is parsed in the browser

The ING export is decoded (Windows-1252) and parsed on the client. The API receives already-parsed rows, each with its amount in cents and its import hash. This lets the review step show each row's month, rule category and "already imported" status before anything is sent, and keeps the Worker free of file handling and encoding quirks. Because of this, the API trusts the client's parsing: a bug in the parser can't be fixed by redeploying only the backend.
