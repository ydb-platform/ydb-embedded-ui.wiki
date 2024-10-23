### Tracing
To add tracing to all requests you should write in browser console:
```js
localStorage.enable_tracing_for_all_requests = "true"
```
It will add `X-Want-Trace: 1` header to all requests. Tracing data will be in `Traceresponse` response header