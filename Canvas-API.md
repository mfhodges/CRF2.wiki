 :wrench: ***DRAFT*** :pencil:


All of the celery jobs ( add link to celery job wiki ) leverage the Canvas API. Since the API is throttled and has a penalty for parallel requests, this is why (almost) all of the Canvas API calls are handled through celery. Celery allows for the API calls to be viewed as jobs and be strictly run sequentially.


The the API calls are to process the Course Site Requests. These Requests are processed in a FIFO order, giving priority to the oldest requests.


***
Sources . 
https://community.canvaslms.com/docs/DOC-8381-api-rate-limiting