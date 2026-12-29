Last updated: 2026-12-10

# مكتبة httpx2 للغة APL

مكتبة httpx2 للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `httpx2`.

## التثبيت

```
عمار مكتبة تحميل httpx2
```

أو من داخل مشروعك:

```apl
استورد httpx2
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `httpx2`، فلازم تكون متسطبة:

```
pip install httpx2
```

## الكلمات اللي بتضيفها

**244 عنصراً عربياً** (الدوال: 178، الثوابت: 66).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `هتبكس_2_ASGI_ترانسبورت` | `httpx2.ASGITransport` | دالة |
| `هتبكس_2_ASGI_ترانسبورت_هاندل_اسينك_ريكويست` | `httpx2.ASGITransport.handle_async_request` | دالة |
| `هتبكس_2_HTTP_ترانسبورت` | `httpx2.HTTPTransport` | دالة |
| `هتبكس_2_HTTP_ترانسبورت_أغلق` | `httpx2.HTTPTransport.close` | دالة |
| `هتبكس_2_HTTP_ترانسبورت_هاندل_ريكويست` | `httpx2.HTTPTransport.handle_request` | دالة |
| `هتبكس_2_HTTP_خطأ` | `httpx2.HTTPError` | دالة |
| `هتبكس_2_HTTP_ستاتوس_خطأ` | `httpx2.HTTPStatusError` | دالة |
| `هتبكس_2_SSE_خطأ` | `httpx2.SSEError` | دالة |
| `هتبكس_2_URL` | `httpx2.URL` | دالة |
| `هتبكس_2_URL_اربط` | `httpx2.URL.join` | دالة |
| `هتبكس_2_URL_انسخ_أضف_بارام` | `httpx2.URL.copy_add_param` | دالة |
| `هتبكس_2_URL_انسخ_احذف_بارام` | `httpx2.URL.copy_remove_param` | دالة |
| `هتبكس_2_URL_انسخ_ضبط_بارام` | `httpx2.URL.copy_set_param` | دالة |
| `هتبكس_2_URL_انسخ_ميرج_بارامس` | `httpx2.URL.copy_merge_params` | دالة |
| `هتبكس_2_URL_انسخ_ويث` | `httpx2.URL.copy_with` | دالة |
| `هتبكس_2_WSGI_ترانسبورت` | `httpx2.WSGITransport` | دالة |
| `هتبكس_2_WSGI_ترانسبورت_هاندل_ريكويست` | `httpx2.WSGITransport.handle_request` | دالة |
| `هتبكس_2_أساس_ترانسبورت` | `httpx2.BaseTransport` | دالة |
| `هتبكس_2_أساس_ترانسبورت_أغلق` | `httpx2.BaseTransport.close` | دالة |
| `هتبكس_2_أساس_ترانسبورت_هاندل_ريكويست` | `httpx2.BaseTransport.handle_request` | دالة |
| `هتبكس_2_أغلق_خطأ` | `httpx2.CloseError` | دالة |
| `هتبكس_2_إنشاء_سل_كونتيكست` | `httpx2.create_ssl_context` | دالة |
| `هتبكس_2_احذف` | `httpx2.delete` | دالة |
| `هتبكس_2_اسينك_HTTP_ترانسبورت` | `httpx2.AsyncHTTPTransport` | دالة |
| `هتبكس_2_اسينك_HTTP_ترانسبورت_اكلوس` | `httpx2.AsyncHTTPTransport.aclose` | دالة |
| `هتبكس_2_اسينك_HTTP_ترانسبورت_هاندل_اسينك_ريكويست` | `httpx2.AsyncHTTPTransport.handle_async_request` | دالة |
| `هتبكس_2_اسينك_أساس_ترانسبورت` | `httpx2.AsyncBaseTransport` | دالة |
| `هتبكس_2_اسينك_أساس_ترانسبورت_اكلوس` | `httpx2.AsyncBaseTransport.aclose` | دالة |
| `هتبكس_2_اسينك_أساس_ترانسبورت_هاندل_اسينك_ريكويست` | `httpx2.AsyncBaseTransport.handle_async_request` | دالة |
| `هتبكس_2_اسينك_بيت_تدفق` | `httpx2.AsyncByteStream` | دالة |
| `هتبكس_2_اسينك_بيت_تدفق_اكلوس` | `httpx2.AsyncByteStream.aclose` | دالة |
| `هتبكس_2_اسينك_كلينت` | `httpx2.AsyncClient` | دالة |
| `هتبكس_2_اسينك_كلينت_احذف` | `httpx2.AsyncClient.delete` | دالة |
| `هتبكس_2_اسينك_كلينت_اكلوس` | `httpx2.AsyncClient.aclose` | دالة |
| `هتبكس_2_اسينك_كلينت_باتش` | `httpx2.AsyncClient.patch` | دالة |
| `هتبكس_2_اسينك_كلينت_بوت` | `httpx2.AsyncClient.put` | دالة |
| `هتبكس_2_اسينك_كلينت_بوست` | `httpx2.AsyncClient.post` | دالة |
| `هتبكس_2_اسينك_كلينت_تدفق` | `httpx2.AsyncClient.stream` | دالة |
| `هتبكس_2_اسينك_كلينت_جلب` | `httpx2.AsyncClient.get` | دالة |
| `هتبكس_2_اسينك_كلينت_خيارات` | `httpx2.AsyncClient.options` | دالة |
| `هتبكس_2_اسينك_كلينت_رأس` | `httpx2.AsyncClient.head` | دالة |
| `هتبكس_2_اسينك_كلينت_ريكويست` | `httpx2.AsyncClient.request` | دالة |
| `هتبكس_2_اسينك_كلينت_س` | `httpx2.AsyncClient.sse` | دالة |
| `هتبكس_2_اسينك_كلينت_سيند` | `httpx2.AsyncClient.send` | دالة |
| `هتبكس_2_اسينك_كلينت_كويري` | `httpx2.AsyncClient.query` | دالة |
| `هتبكس_2_اسينك_كلينت_ويبسوكيت` | `httpx2.AsyncClient.websocket` | دالة |
| `هتبكس_2_اقرأ_خطأ` | `httpx2.ReadError` | دالة |
| `هتبكس_2_اقرأ_مهلة` | `httpx2.ReadTimeout` | دالة |
| `هتبكس_2_اكتب_خطأ` | `httpx2.WriteError` | دالة |
| `هتبكس_2_اكتب_مهلة` | `httpx2.WriteTimeout` | دالة |
| `هتبكس_2_الياس_هتبكس` | `httpx2.alias_httpx` | دالة |
| `هتبكس_2_اوث` | `httpx2.Auth` | دالة |
| `هتبكس_2_اوث_اسينك_اوث_فلو` | `httpx2.Auth.async_auth_flow` | دالة |
| `هتبكس_2_اوث_اوث_فلو` | `httpx2.Auth.auth_flow` | دالة |
| `هتبكس_2_اوث_تزامن_اوث_فلو` | `httpx2.Auth.sync_auth_flow` | دالة |
| `هتبكس_2_باتش` | `httpx2.patch` | دالة |
| `هتبكس_2_باسيك_اوث` | `httpx2.BasicAuth` | دالة |
| `هتبكس_2_باسيك_اوث_اوث_فلو` | `httpx2.BasicAuth.auth_flow` | دالة |
| `هتبكس_2_بروتوكول_خطأ` | `httpx2.ProtocolError` | دالة |
| `هتبكس_2_بروكسي` | `httpx2.Proxy` | دالة |
| `هتبكس_2_بروكسي_خطأ` | `httpx2.ProxyError` | دالة |
| `هتبكس_2_بوت` | `httpx2.put` | دالة |
| `هتبكس_2_بوست` | `httpx2.post` | دالة |
| `هتبكس_2_بول_مهلة` | `httpx2.PoolTimeout` | دالة |
| `هتبكس_2_بيت_تدفق` | `httpx2.ByteStream` | دالة |
| `هتبكس_2_تدفق` | `httpx2.stream` | دالة |
| `هتبكس_2_تدفق_خطأ` | `httpx2.StreamError` | دالة |
| `هتبكس_2_تدفق_كلوسيد` | `httpx2.StreamClosed` | دالة |
| `هتبكس_2_تدفق_كونسوميد` | `httpx2.StreamConsumed` | دالة |
| `هتبكس_2_ترانسبورت_خطأ` | `httpx2.TransportError` | دالة |
| `هتبكس_2_تزامن_بيت_تدفق` | `httpx2.SyncByteStream` | دالة |
| `هتبكس_2_تزامن_بيت_تدفق_أغلق` | `httpx2.SyncByteStream.close` | دالة |
| `هتبكس_2_تو_كثير_ريديريكتس` | `httpx2.TooManyRedirects` | دالة |
| `هتبكس_2_جلب` | `httpx2.get` | دالة |
| `هتبكس_2_خيارات` | `httpx2.options` | دالة |
| `هتبكس_2_ديجيست_اوث` | `httpx2.DigestAuth` | دالة |
| `هتبكس_2_ديجيست_اوث_اوث_فلو` | `httpx2.DigestAuth.auth_flow` | دالة |
| `هتبكس_2_ديكودينج_خطأ` | `httpx2.DecodingError` | دالة |
| `هتبكس_2_رأس` | `httpx2.head` | دالة |
| `هتبكس_2_ريسبونس` | `httpx2.Response` | دالة |
| `هتبكس_2_ريسبونس_أغلق` | `httpx2.Response.close` | دالة |
| `هتبكس_2_ريسبونس_اريد` | `httpx2.Response.aread` | دالة |
| `هتبكس_2_ريسبونس_اقرأ` | `httpx2.Response.read` | دالة |
| `هتبكس_2_ريسبونس_اكلوس` | `httpx2.Response.aclose` | دالة |
| `هتبكس_2_ريسبونس_تكرار_أسطر` | `httpx2.Response.iter_lines` | دالة |
| `هتبكس_2_ريسبونس_تكرار_بايتات` | `httpx2.Response.iter_bytes` | دالة |
| `هتبكس_2_ريسبونس_تكرار_راو` | `httpx2.Response.iter_raw` | دالة |
| `هتبكس_2_ريسبونس_تكرار_نص` | `httpx2.Response.iter_text` | دالة |
| `هتبكس_2_ريسبونس_جسون` | `httpx2.Response.json` | دالة |
| `هتبكس_2_ريسبونس_ريس_فور_ستاتوس` | `httpx2.Response.raise_for_status` | دالة |
| `هتبكس_2_ريسبونس_نوت_اقرأ` | `httpx2.ResponseNotRead` | دالة |
| `هتبكس_2_ريسبونس_يتير_أسطر` | `httpx2.Response.aiter_lines` | دالة |
| `هتبكس_2_ريسبونس_يتير_بايتات` | `httpx2.Response.aiter_bytes` | دالة |
| `هتبكس_2_ريسبونس_يتير_راو` | `httpx2.Response.aiter_raw` | دالة |
| `هتبكس_2_ريسبونس_يتير_نص` | `httpx2.Response.aiter_text` | دالة |
| `هتبكس_2_ريكويست` | `httpx2.Request` | دالة |
| `هتبكس_2_ريكويست_2` | `httpx2.request` | دالة |
| `هتبكس_2_ريكويست_اريد` | `httpx2.Request.aread` | دالة |
| `هتبكس_2_ريكويست_اقرأ` | `httpx2.Request.read` | دالة |
| `هتبكس_2_ريكويست_خطأ` | `httpx2.RequestError` | دالة |
| `هتبكس_2_ريكويست_نوت_اقرأ` | `httpx2.RequestNotRead` | دالة |
| `هتبكس_2_ريموت_بروتوكول_خطأ` | `httpx2.RemoteProtocolError` | دالة |
| `هتبكس_2_سيرفير_سينت_يفينت` | `httpx2.ServerSentEvent` | دالة |
| `هتبكس_2_سيرفير_سينت_يفينت_جسون` | `httpx2.ServerSentEvent.json` | دالة |
| `هتبكس_2_فونكتيون_اوث` | `httpx2.FunctionAuth` | دالة |
| `هتبكس_2_فونكتيون_اوث_اوث_فلو` | `httpx2.FunctionAuth.auth_flow` | دالة |
| `هتبكس_2_كلينت` | `httpx2.Client` | دالة |
| `هتبكس_2_كلينت_أغلق` | `httpx2.Client.close` | دالة |
| `هتبكس_2_كلينت_احذف` | `httpx2.Client.delete` | دالة |
| `هتبكس_2_كلينت_باتش` | `httpx2.Client.patch` | دالة |
| `هتبكس_2_كلينت_بوت` | `httpx2.Client.put` | دالة |
| `هتبكس_2_كلينت_بوست` | `httpx2.Client.post` | دالة |
| `هتبكس_2_كلينت_تدفق` | `httpx2.Client.stream` | دالة |
| `هتبكس_2_كلينت_جلب` | `httpx2.Client.get` | دالة |
| `هتبكس_2_كلينت_خيارات` | `httpx2.Client.options` | دالة |
| `هتبكس_2_كلينت_رأس` | `httpx2.Client.head` | دالة |
| `هتبكس_2_كلينت_ريكويست` | `httpx2.Client.request` | دالة |
| `هتبكس_2_كلينت_س` | `httpx2.Client.sse` | دالة |
| `هتبكس_2_كلينت_سيند` | `httpx2.Client.send` | دالة |
| `هتبكس_2_كلينت_كويري` | `httpx2.Client.query` | دالة |
| `هتبكس_2_كلينت_ويبسوكيت` | `httpx2.Client.websocket` | دالة |
| `هتبكس_2_كوديس` | `httpx2.codes` | دالة |
| `هتبكس_2_كوديس_جلب_ريسون_فراس` | `httpx2.codes.get_reason_phrase` | دالة |
| `هتبكس_2_كوديس_هل_خطأ` | `httpx2.codes.is_error` | دالة |
| `هتبكس_2_كوديس_هل_ريديريكت` | `httpx2.codes.is_redirect` | دالة |
| `هتبكس_2_كوديس_هل_سوكسيس` | `httpx2.codes.is_success` | دالة |
| `هتبكس_2_كوديس_هل_سيرفير_خطأ` | `httpx2.codes.is_server_error` | دالة |
| `هتبكس_2_كوديس_هل_كلينت_خطأ` | `httpx2.codes.is_client_error` | دالة |
| `هتبكس_2_كوديس_هل_ينفورماتيونال` | `httpx2.codes.is_informational` | دالة |
| `هتبكس_2_كوكي_كونفليكت` | `httpx2.CookieConflict` | دالة |
| `هتبكس_2_كوكيس` | `httpx2.Cookies` | دالة |
| `هتبكس_2_كوكيس_احذف` | `httpx2.Cookies.delete` | دالة |
| `هتبكس_2_كوكيس_امسح` | `httpx2.Cookies.clear` | دالة |
| `هتبكس_2_كوكيس_جلب` | `httpx2.Cookies.get` | دالة |
| `هتبكس_2_كوكيس_حدّث` | `httpx2.Cookies.update` | دالة |
| `هتبكس_2_كوكيس_ضبط` | `httpx2.Cookies.set` | دالة |
| `هتبكس_2_كوكيس_ضبط_كوكي_هيدير` | `httpx2.Cookies.set_cookie_header` | دالة |
| `هتبكس_2_كوكيس_يكستراكت_كوكيس` | `httpx2.Cookies.extract_cookies` | دالة |
| `هتبكس_2_كونيكت_خطأ` | `httpx2.ConnectError` | دالة |
| `هتبكس_2_كونيكت_مهلة` | `httpx2.ConnectTimeout` | دالة |
| `هتبكس_2_كويري` | `httpx2.query` | دالة |
| `هتبكس_2_كويري_بارامس` | `httpx2.QueryParams` | دالة |
| `هتبكس_2_كويري_بارامس_أضف` | `httpx2.QueryParams.add` | دالة |
| `هتبكس_2_كويري_بارامس_احذف` | `httpx2.QueryParams.remove` | دالة |
| `هتبكس_2_كويري_بارامس_جلب` | `httpx2.QueryParams.get` | دالة |
| `هتبكس_2_كويري_بارامس_جلب_قائمة` | `httpx2.QueryParams.get_list` | دالة |
| `هتبكس_2_كويري_بارامس_حدّث` | `httpx2.QueryParams.update` | دالة |
| `هتبكس_2_كويري_بارامس_ضبط` | `httpx2.QueryParams.set` | دالة |
| `هتبكس_2_كويري_بارامس_عناصر` | `httpx2.QueryParams.items` | دالة |
| `هتبكس_2_كويري_بارامس_قيم` | `httpx2.QueryParams.values` | دالة |
| `هتبكس_2_كويري_بارامس_مفاتيح` | `httpx2.QueryParams.keys` | دالة |
| `هتبكس_2_كويري_بارامس_مولتي_عناصر` | `httpx2.QueryParams.multi_items` | دالة |
| `هتبكس_2_كويري_بارامس_ميرج` | `httpx2.QueryParams.merge` | دالة |
| `هتبكس_2_لوكال_بروتوكول_خطأ` | `httpx2.LocalProtocolError` | دالة |
| `هتبكس_2_ليميتس` | `httpx2.Limits` | دالة |
| `هتبكس_2_مهلة` | `httpx2.Timeout` | دالة |
| `هتبكس_2_مهلة_اس_قاموس` | `httpx2.Timeout.as_dict` | دالة |
| `هتبكس_2_مهلة_استثناء` | `httpx2.TimeoutException` | دالة |
| `هتبكس_2_موك_ترانسبورت` | `httpx2.MockTransport` | دالة |
| `هتبكس_2_موك_ترانسبورت_هاندل_اسينك_ريكويست` | `httpx2.MockTransport.handle_async_request` | دالة |
| `هتبكس_2_موك_ترانسبورت_هاندل_ريكويست` | `httpx2.MockTransport.handle_request` | دالة |
| `هتبكس_2_نيت_RC_اوث` | `httpx2.NetRCAuth` | دالة |
| `هتبكس_2_نيت_RC_اوث_اوث_فلو` | `httpx2.NetRCAuth.auth_flow` | دالة |
| `هتبكس_2_نيتورك_خطأ` | `httpx2.NetworkError` | دالة |
| `هتبكس_2_هيديرس` | `httpx2.Headers` | دالة |
| `هتبكس_2_هيديرس_انسخ` | `httpx2.Headers.copy` | دالة |
| `هتبكس_2_هيديرس_جلب` | `httpx2.Headers.get` | دالة |
| `هتبكس_2_هيديرس_جلب_قائمة` | `httpx2.Headers.get_list` | دالة |
| `هتبكس_2_هيديرس_حدّث` | `httpx2.Headers.update` | دالة |
| `هتبكس_2_هيديرس_عناصر` | `httpx2.Headers.items` | دالة |
| `هتبكس_2_هيديرس_قيم` | `httpx2.Headers.values` | دالة |
| `هتبكس_2_هيديرس_مفاتيح` | `httpx2.Headers.keys` | دالة |
| `هتبكس_2_هيديرس_مولتي_عناصر` | `httpx2.Headers.multi_items` | دالة |
| `هتبكس_2_وريجين` | `httpx2.Origin` | دالة |
| `هتبكس_2_ونسوبورتيد_بروتوكول` | `httpx2.UnsupportedProtocol` | دالة |
| `هتبكس_2_ويبسوكيت` | `httpx2.websocket` | دالة |
| `هتبكس_2_يفينت_ساورك` | `httpx2.EventSource` | دالة |
| `هتبكس_2_ينفاليد_URL` | `httpx2.InvalidURL` | دالة |
| `هتبكس_2_كوديس_BAD_جاتيوي` | `httpx2.codes.BAD_GATEWAY` | ثابت |
| `هتبكس_2_كوديس_BAD_ريكويست` | `httpx2.codes.BAD_REQUEST` | ثابت |
| `هتبكس_2_كوديس_EARLY_HINTS` | `httpx2.codes.EARLY_HINTS` | ثابت |
| `هتبكس_2_كوديس_FOUND` | `httpx2.codes.FOUND` | ثابت |
| `هتبكس_2_كوديس_GONE` | `httpx2.codes.GONE` | ثابت |
| `هتبكس_2_كوديس_HTTP_فيرسيون_NOT_سوبورتيد` | `httpx2.codes.HTTP_VERSION_NOT_SUPPORTED` | ثابت |
| `هتبكس_2_كوديس_IM_A_تيبوت` | `httpx2.codes.IM_A_TEAPOT` | ثابت |
| `هتبكس_2_كوديس_IM_USED` | `httpx2.codes.IM_USED` | ثابت |
| `هتبكس_2_كوديس_LOOP_ديتيكتيد` | `httpx2.codes.LOOP_DETECTED` | ثابت |
| `هتبكس_2_كوديس_MOVED_بيرمانينتلي` | `httpx2.codes.MOVED_PERMANENTLY` | ثابت |
| `هتبكس_2_كوديس_MULTI_ستاتوس` | `httpx2.codes.MULTI_STATUS` | ثابت |
| `هتبكس_2_كوديس_NON_اوثوريتاتيف_ينفورماتيون` | `httpx2.codes.NON_AUTHORITATIVE_INFORMATION` | ثابت |
| `هتبكس_2_كوديس_NOT_FOUND` | `httpx2.codes.NOT_FOUND` | ثابت |
| `هتبكس_2_كوديس_NOT_اكسيبتابل` | `httpx2.codes.NOT_ACCEPTABLE` | ثابت |
| `هتبكس_2_كوديس_NOT_موديفيد` | `httpx2.codes.NOT_MODIFIED` | ثابت |
| `هتبكس_2_كوديس_NOT_يكستينديد` | `httpx2.codes.NOT_EXTENDED` | ثابت |
| `هتبكس_2_كوديس_NOT_يمبليمينتيد` | `httpx2.codes.NOT_IMPLEMENTED` | ثابت |
| `هتبكس_2_كوديس_NO_كونتينت` | `httpx2.codes.NO_CONTENT` | ثابت |
| `هتبكس_2_كوديس_OK` | `httpx2.codes.OK` | ثابت |
| `هتبكس_2_كوديس_PROXY_اوثينتيكاتيون_ريكويريد` | `httpx2.codes.PROXY_AUTHENTICATION_REQUIRED` | ثابت |
| `هتبكس_2_كوديس_RANGE_NOT_ساتيسفيابل` | `httpx2.codes.RANGE_NOT_SATISFIABLE` | ثابت |
| `هتبكس_2_كوديس_RESET_كونتينت` | `httpx2.codes.RESET_CONTENT` | ثابت |
| `هتبكس_2_كوديس_SEE_OTHER` | `httpx2.codes.SEE_OTHER` | ثابت |
| `هتبكس_2_كوديس_TOO_EARLY` | `httpx2.codes.TOO_EARLY` | ثابت |
| `هتبكس_2_كوديس_TOO_MANY_ريكويستس` | `httpx2.codes.TOO_MANY_REQUESTS` | ثابت |
| `هتبكس_2_كوديس_URI_TOO_LONG` | `httpx2.codes.URI_TOO_LONG` | ثابت |
| `هتبكس_2_كوديس_USE_PROXY` | `httpx2.codes.USE_PROXY` | ثابت |
| `هتبكس_2_كوديس_اكسيبتيد` | `httpx2.codes.ACCEPTED` | ثابت |
| `هتبكس_2_كوديس_الريدي_ريبورتيد` | `httpx2.codes.ALREADY_REPORTED` | ثابت |
| `هتبكس_2_كوديس_بارتيال_كونتينت` | `httpx2.codes.PARTIAL_CONTENT` | ثابت |
| `هتبكس_2_كوديس_بروسيسينج` | `httpx2.codes.PROCESSING` | ثابت |
| `هتبكس_2_كوديس_بريكونديتيون_ريكويريد` | `httpx2.codes.PRECONDITION_REQUIRED` | ثابت |
| `هتبكس_2_كوديس_بريكونديتيون_فيليد` | `httpx2.codes.PRECONDITION_FAILED` | ثابت |
| `هتبكس_2_كوديس_بيرمانينت_ريديريكت` | `httpx2.codes.PERMANENT_REDIRECT` | ثابت |
| `هتبكس_2_كوديس_بيمينت_ريكويريد` | `httpx2.codes.PAYMENT_REQUIRED` | ثابت |
| `هتبكس_2_كوديس_تيمبوراري_ريديريكت` | `httpx2.codes.TEMPORARY_REDIRECT` | ثابت |
| `هتبكس_2_كوديس_جاتيوي_مهلة` | `httpx2.codes.GATEWAY_TIMEOUT` | ثابت |
| `هتبكس_2_كوديس_ريكويست_URI_TOO_LONG` | `httpx2.codes.REQUEST_URI_TOO_LONG` | ثابت |
| `هتبكس_2_كوديس_ريكويست_مهلة` | `httpx2.codes.REQUEST_TIMEOUT` | ثابت |
| `هتبكس_2_كوديس_ريكويست_هيدير_فيلدس_TOO_LARGE` | `httpx2.codes.REQUEST_HEADER_FIELDS_TOO_LARGE` | ثابت |
| `هتبكس_2_كوديس_ريكويست_ينتيتي_TOO_LARGE` | `httpx2.codes.REQUEST_ENTITY_TOO_LARGE` | ثابت |
| `هتبكس_2_كوديس_ريكويستيد_RANGE_NOT_ساتيسفيابل` | `httpx2.codes.REQUESTED_RANGE_NOT_SATISFIABLE` | ثابت |
| `هتبكس_2_كوديس_سويتشينج_بروتوكولس` | `httpx2.codes.SWITCHING_PROTOCOLS` | ثابت |
| `هتبكس_2_كوديس_سيرفيك_ونافيلابل` | `httpx2.codes.SERVICE_UNAVAILABLE` | ثابت |
| `هتبكس_2_كوديس_طول_ريكويريد` | `httpx2.codes.LENGTH_REQUIRED` | ثابت |
| `هتبكس_2_كوديس_فاريانت_ALSO_نيجوتياتيس` | `httpx2.codes.VARIANT_ALSO_NEGOTIATES` | ثابت |
| `هتبكس_2_كوديس_فوربيدين` | `httpx2.codes.FORBIDDEN` | ثابت |
| `هتبكس_2_كوديس_فيليد_ديبيندينسي` | `httpx2.codes.FAILED_DEPENDENCY` | ثابت |
| `هتبكس_2_كوديس_كريتيد` | `httpx2.codes.CREATED` | ثابت |
| `هتبكس_2_كوديس_كونتينت_TOO_LARGE` | `httpx2.codes.CONTENT_TOO_LARGE` | ثابت |
| `هتبكس_2_كوديس_كونتينوي` | `httpx2.codes.CONTINUE` | ثابت |
| `هتبكس_2_كوديس_كونفليكت` | `httpx2.codes.CONFLICT` | ثابت |
| `هتبكس_2_كوديس_لوكيد` | `httpx2.codes.LOCKED` | ثابت |
| `هتبكس_2_كوديس_مولتيبل_تشويسيس` | `httpx2.codes.MULTIPLE_CHOICES` | ثابت |
| `هتبكس_2_كوديس_ميثود_NOT_الويد` | `httpx2.codes.METHOD_NOT_ALLOWED` | ثابت |
| `هتبكس_2_كوديس_ميسديريكتيد_ريكويست` | `httpx2.codes.MISDIRECTED_REQUEST` | ثابت |
| `هتبكس_2_كوديس_نيتورك_اوثينتيكاتيون_ريكويريد` | `httpx2.codes.NETWORK_AUTHENTICATION_REQUIRED` | ثابت |
| `هتبكس_2_كوديس_وبجراد_ريكويريد` | `httpx2.codes.UPGRADE_REQUIRED` | ثابت |
| `هتبكس_2_كوديس_ونافيلابل_FOR_LEGAL_ريسونس` | `httpx2.codes.UNAVAILABLE_FOR_LEGAL_REASONS` | ثابت |
| `هتبكس_2_كوديس_وناوثوريزيد` | `httpx2.codes.UNAUTHORIZED` | ثابت |
| `هتبكس_2_كوديس_ونبروسيسابل_كونتينت` | `httpx2.codes.UNPROCESSABLE_CONTENT` | ثابت |
| `هتبكس_2_كوديس_ونبروسيسابل_ينتيتي` | `httpx2.codes.UNPROCESSABLE_ENTITY` | ثابت |
| `هتبكس_2_كوديس_ونسوبورتيد_MEDIA_TYPE` | `httpx2.codes.UNSUPPORTED_MEDIA_TYPE` | ثابت |
| `هتبكس_2_كوديس_يكسبيكتاتيون_فيليد` | `httpx2.codes.EXPECTATION_FAILED` | ثابت |
| `هتبكس_2_كوديس_ينتيرنال_سيرفير_ERROR` | `httpx2.codes.INTERNAL_SERVER_ERROR` | ثابت |
| `هتبكس_2_كوديس_ينسوفيسينت_ستوراج` | `httpx2.codes.INSUFFICIENT_STORAGE` | ثابت |
