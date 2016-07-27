# Back-end API description

## About service:

### Get information about the platform, which keeps the community informed about vision, goals and rules of the research group
Method: GET <br>
API_URL + pages/about <br>
Responses:<br>
`400: {"message": ""}`<br>
`200: {"content": ""}`
<br>

### Update information about the platform (requires 'admin' role)
Method: POST <br>
API_URL + pages/about 
<br>

## Researches service:

### Get research's tags
Method: GET<br>
API_URL + researches/tags <br>
Responses:<br>
`400: {"message": ''}`<br>
`200: {"tags": []}`
<br>

### Create new research
Method: POST <br>
API_URL + researches 
<br>

### Edit existing research
Method: PUT <br>
API_URL + researches/{researchId}
<br>

### Search researches by following criterias: tag, keyword, status (active or all), page. "Page" - increment after each editional portion of researches was loaded. All params are optional.
Method: GET<br>
API_URL + queries/researches?keyword={keyword}&status={active or ""}&tag={tag}&page={page} <br>
Responses:<br>
`400: {"message": ''}`<br>
`200: {"researches": [{"status": "", "description": {"detailed": "", "brief": ""}, "area": "", "title": "", "created": "date", "image_url": "url", "relationship_type": "NONE", "id": "", "tags": []}], "supervisor": {"status": "", "supervisor_in": 2, "created_forums": 3, "researcher_in": 0, "posted_messages": 1, "id": "", "email": "", "name": ""}, "researchers": [{"status": "", "supervisor_in": 0, "created_forums": 0, "researcher_in": 1, "posted_messages": 0, "id": "", "email": "", "name": ""}, {"status": "", "supervisor_in": 0, "created_forums": 0, "researcher_in": 1, "posted_messages": 0, "id": "", "email": "", "name": ""}]}`
<br>
