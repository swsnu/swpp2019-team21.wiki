## Valid Method

| Model | API ## Valid Method

| Model           | API                         | GET                                                      | POST                   | PUT                   | DELETE                 |
| --------------- | --------------------------- | -------------------------------------------------------- | ---------------------- | --------------------- | ---------------------- |
| **User**        | `/sign-up`                  | X                                                        | Create new user        | X                     | X                      |
|                 | `/sign-in`                  | X                                                        | Log in                 | X                     | X                      |
|                 | `/sign-out`                 | Log out                                                  | X                      | X                     | X                      |
|                 | `/user`                     | Get info about logged in user                            | X                      | Edit specified user   | X                      |
| **Adpost**      | `/adpost`                   | Get all Adpost                                           | Create new adpost      | X                     | X                      |
|                 | `/adpost/:id`               | Get specified adpost                                     | X                      | Edit specified adpost | Delete specifid Adpost |
|                 | `/adpost/by-userid/:userid` | Get adpost list by userid                                | X                      | X                     | X                      |
|                 | `/adpost/by-tag/:tag`       | Get adpost list by tag                                   | X                      | X                     | X                      |
|                 | `/adpost/hottest`           | Get adpost list by popularity                            | X                      | X                     | X                      |
|                 | `/adpost/recent`            | Get adpost list by uploaded time                         | X                      | X                     | X                      |
|                 | `/adpost/search/:str`       | Get adpost list by string query                          | X                      | X                     | X                      |
|                 | `/adpost/custom/:userid`    | Get adpost list by interest's tags                       | X                      | X                     | X                      |
| **Adreception** | `/adpost/:id/adreception`   | Get one's Adreception of the Adpost                      | Create new adreception | X                     | X                      |
|                 | `/adreception/:id`          | Get specified adreception                                | X                      | Increase Ad views     | X                      |
|                 | `/adreception/:id/visit`    | Icrease Adreceptions' `views`, Redirect to `ùnique_link` | X                      | X                     | X                      |
| **Tag**         | `/tag`                      | X                                                        | Create new tag         | X                     | X                      |
|                 | `/tag/search/:pattern`      | Get list of tags which start with 'pattern'              | X                      | X                     | X                      |
| **Question**    | `/question/:adpostid`       | Get question list by adpost_id                           | Create new question    | X                     | X                      |

## Response Http Code Specification

### Http Response Codes

| Code Name                   | Number  | Description                                                                                                             |
| --------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------- |
| `RESPONSE_SUCCESS`          | **200** | Request was responded successfully                                                                                      |
| `RESPONSE_CREATED`          | **201** | Request has created new resources successfully.                                                                         |
| `RESPONSE_NOCONTENT`        | **204** | Request was responded successfully but without any content.                                                             |
| `RESPONSE_BADREQUEST`       | **400** | Failed to decode request body or failed to retrieve necessary key-value from json (KeyError).                           |
| `RESPONSE_UNAUTHORIZED`     | **401** | Request requires authentication. This should be returned if you are requesting without signing in.                      |
| `RESPONSE_FORBIDDEN`        | **403** | Request is forbidden. This should be returned if your request tries to modify resources of which you are not the owner. |
| `RESPONSE_NOTFOUND`         | **404** | Requested resource is not found.                                                                                        |
| `RESPONSE_METHODNOTALLOWED` | **405** | Requested URL does not allow the method of the request.                                                                 |

```python
RESPONSE_CODE = {
  RESPONSE_SUCCESS: 200, # Request was responded successfully
  RESPONSE_CREATED: 201, # Request has created new resources successfully.
  RESPONSE_NOCONTENT: 204, # Request was responded successfully but without any content.
  RESPONSE_BADREQUEST: 400, # Failed to decode request body or failed to retrieve necessary key-value from json (KeyError). equals to HttpResponseBadRequest(HttpResponse)
  RESPONSE_UNAUTHORIZED: 401, # Request requires authentication. This should be returned if you are requesting w/o signing in.
  RESPONSE_FORBIDDEN: 403, # Request is forbidden. This should be returned if your request tries to modify resources of which you are not the owner. equals to HttpResponseForbidden(HttpResponse)
  RESPONSE_NOTFOUND: 404, # Requested resource is not found. equals to HttpResponseNotFound(HttpResponse)
  RESPONSE_METHODNOTALLOWED: 405 # Requested URL does not allow the method of the request. equals to HttpResponseNotAllowed(HttpResponse)
}



```

### Response Failure Code Priority

> Prior specification has the higher priority.

- For all non-allowed requests (X marked in the API table), response with 405 (and any information must not be modified).
- For all requests about article and comment without signing in, response with 401 (and any information must not be modified).
- For all requests about non-existing article and comment, response with 404 (and any information must not be modified).
- For all PUT and DELETE requests from non-author, response with 403 (and any information must not be modified).
- For all invalid json request, response with 400 (and any information must not be modified).

```python
@check_valid_method([GET, POST])
@check_is_authenticated
@check_article_exist
@check_is_permitted
@check_valid_json
def my_view()
  # ...
```

## Detailed http method

> We build code with FBV

| Function | Method | Request Json | Response Json(On Success) | Action | restriction |
| -------- | ------ | ------------ | ------------------------- | ------ | ----------- |


- **signup:POST**
  - Request Json
    - `{'first_name', 'last_name', 'nickname, 'password', 'email', 'tags'}`
  - Response Json
    - Empty(201)
  - Action
    - signup user, put new tags
  - Error Handling
    - 400 on duplicated email
- **signin:POST**
  - Request Json
    - `{'password', 'email'}`
  - Response Json
    - Empty(200)
  - Action
    - signin user
  - Restriction
    - 401 on password & email unmatch
- **signout:GET**
  - Request Json
    - Empty
  - Response Json
    - Empty(204)
  - Action
    - sign out user(204)
  - Restriction
    - 401 on user not auth
- **get_user:GET**
  - Request Json
    - Empty
  - Response Json
    - `{'first_name', 'last_name', 'nickname', 'email', 'interest_tags'}`
  - Action
    - Get User by session-id on cookie
  - Restriction
    - 404 on no user
    - 401 on user not auth
    - 403 on user not permitted
- **get_user:PUT**
  - Request Json
    - `{'firstname', 'lastname', 'nickname', 'interested_tags'}`
  - Response Json
    - Empty(204)
  - Action
    - Modify light-weighted userinfo
  - Restriction
    - 400, 404, 401, 403
- **adpost:GET**
  - Request Json
    - Empty
  - Response Json
    - list consisting of json body of all posts
    - `{ 'id', 'title', 'subtitle', 'thumbnail', 'target_views', 'total_views', 'expiry_date', 'interest_tags' }
  - Action
    - Get all adpost
- **adpost:POST**
  - Request Json
    - `{ ‘title’, ‘subtitle’, ‘content’, 'thumbnail‘, 'image’, ‘ad_link’, ‘target_views’,‘total_views’, 'expiry_date', 'interest_tags'}`
  - Response Json
    - Empty(201)
  - Action
    - create Adpost
  - Restriction
    - 401, 400
- **adpost_by_id:GET**
  - Request Json
    - Empty
  - Response Json
    - `{‘id’, ‘owner_id’, ‘title’, ‘subtitle’, ‘content’, 'thumbnail', ‘image’, ‘ad_link’, ‘closed’, ‘target_views’, ‘total_views’, ‘upload_date’, ‘expire_date’, ‘interest_tags’, 'is_owner'}`
  - Action
    - Get Adpost by id
  - Restriction
    - 400
- **adpost_by_id:PUT**
  - Request Json
    - `{‘id’, ‘title’, ‘subtitle’, ‘content’, ‘image’, ‘ad_link’, ‘closed’, 'interest_tags'}`
  - Response Json
    - Empty(200)
  - Action
    - Modify light-weighted Adpost info
  - Restriction
    - 401, 400, 404, 403
- **adpost_by_id:DELETE**
  - Request Json
    - Empty
  - Response Json
    - Empty(204)
  - Restriction
    - 401 on user not logged in
    - 400 on decode failed
    - 404 on post not exist
    - 403 on not permitted
- **adpost_by_owner_id:GET**
  - Request Json
    - Empty
  - Response
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost user has uploaded
  - Restriction
    - 404 on user not exist
- **adpost_by_participant_id:GET**
  - Request Json
    - Empty
  - Response
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost user is participating
  - Restriction
    - 404 on user not exist
- **adpost_by_tag:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost which includes the given tag as its tag, sorted by ud, in descending order.
  - Restriction
    - _Default_
- **adpost_by_popularity:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost sorted by `total_views', in descending order
  - Restriction
    - _Default_
- **adpost_by_recent:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost which sorted by `upload_date`, in descending order
  - Restriction
    - _Default_
- **adpost_by_search:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost which include the given string in `title`, `subtitle`, sorted by id, in descending order
  - Restriction
    - _Default_
- **adpost_by_usercustom:GET**
  - Request Json
    - Empty
  - Response Json
    - `{ 'list_title': [{'id', 'title', 'subtitle', 'thumbnail'}], 'list_title': [...], ... ]`
  - Action
    - Get a list of adpost which for specific user
  - Restriction
    - If user is **not logged in**, return default usercustom queryset
    - It contains recent, popular, ... arbitary tags
- **adreception:GET**
  - Request Json
    - Empty
  - Response Json
    - `{'views', 'unique_link', 'owner_id', 'article_id'}`
  - Action
    - Get logged in user's Adreception with arguemnt `article_id`
  - Restriction
    - 401 on user not logged in
    - 404 on no adreception correspond to article_id, user_id
- **adreception:POST**
  - Request Json
    - Empty
  - Response Json
    - `{'views', 'unique_link'}`
  - Action
    - Make Adreception with argument `article_id`, `user_id``
  - Restriction
    - 401 on user not logged in
    - 404 on no adpost correspond to article_id
- **adreception_by_id:GET**
  - Request Json
    - Empty
  - Response Json
    - `{'views', 'unique_link', 'owner_id', 'article_id'}`
  - Action
    - Get Adreception by "adreception_id"
  - Restriction
    - 404 on no Adreception
    - 403 on user not permitted
- **adreception_redirection:GET**
  - Request Json
    - Empty
  - Response Json
    - Empty(200)
  - Action
    - Get Adreception by `adreception_id` than redirect to `unique_url`
  - Restriction
    - 410 on adreception is closed
    - 404 on adreception not exist
- **tag:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'tag_id', 'content', 'usercount', 'postcount'}, ...]` (201)
  - Action
    - Return a list containing all tag data
  - Restriction
    - 401 on user not logged in
    - 400 on decoding failed
- **tag_search:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'content'}, ...]`
  - Action
    - Get list of tags which include given string
  - Restriction - _Default_
         | GET                                                      | POST                   | PUT                   | DELETE                 |
    | --------------- | --------------------------- | -------------------------------------------------------- | ---------------------- | --------------------- | ---------------------- |
    | **User** | `/sign-up` | X | Create new user | X | X |
    | | `/sign-in` | X | Log in | X | X |
    | | `/sign-out` | Log out | X | X | X |
    | | `/user` | Get info about logged in user | X | Edit specified user | X |
    | **Adpost** | `/adpost` | Get all Adpost | Create new adpost | X | X |
    | | `/adpost/:id` | Get specified adpost | X | Edit specified adpost | Delete specifid Adpost |
    | | `/adpost/by-userid/:userid` | Get adpost list by userid | X | X | X |
    | | `/adpost/by-tag/:tag` | Get adpost list by tag | X | X | X |
    | | `/adpost/hottest` | Get adpost list by popularity | X | X | X |
    | | `/adpost/recent` | Get adpost list by uploaded time | X | X | X |
    | | `/adpost/search/:str` | Get adpost list by string query | X | X | X |
    | | `/adpost/custom/:userid` | Get adpost list by interest's tags | X | X | X |
    | **Adreception** | `/adpost/:id/adreception` | Get one's Adreception of the Adpost | Create new adreception | X | X |
    | | `/adreception/:id` | Get specified adreception | X | Increase Ad views | X |
    | | `/adreception/:id/visit` | Icrease Adreceptions' `views`, Redirect to `ùnique_link` | X | X | X |
    | **Tag** | `/tag` | X | Create new tag | X | X |
    | | `/tag/search/:pattern` | Get list of tags which start with 'pattern' | X | X | X |
    | **Question** | `/question/:adpostid` | Get question list by adpost_id | Create new question | X | X |

## Response Http Code Specification

### Http Response Codes

| Code Name                   | Number  | Description                                                                                                             |
| --------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------- |
| `RESPONSE_SUCCESS`          | **200** | Request was responded successfully                                                                                      |
| `RESPONSE_CREATED`          | **201** | Request has created new resources successfully.                                                                         |
| `RESPONSE_NOCONTENT`        | **204** | Request was responded successfully but without any content.                                                             |
| `RESPONSE_BADREQUEST`       | **400** | Failed to decode request body or failed to retrieve necessary key-value from json (KeyError).                           |
| `RESPONSE_UNAUTHORIZED`     | **401** | Request requires authentication. This should be returned if you are requesting without signing in.                      |
| `RESPONSE_FORBIDDEN`        | **403** | Request is forbidden. This should be returned if your request tries to modify resources of which you are not the owner. |
| `RESPONSE_NOTFOUND`         | **404** | Requested resource is not found.                                                                                        |
| `RESPONSE_METHODNOTALLOWED` | **405** | Requested URL does not allow the method of the request.                                                                 |

```python
RESPONSE_CODE = {
  RESPONSE_SUCCESS: 200, # Request was responded successfully
  RESPONSE_CREATED: 201, # Request has created new resources successfully.
  RESPONSE_NOCONTENT: 204, # Request was responded successfully but without any content.
  RESPONSE_BADREQUEST: 400, # Failed to decode request body or failed to retrieve necessary key-value from json (KeyError). equals to HttpResponseBadRequest(HttpResponse)
  RESPONSE_UNAUTHORIZED: 401, # Request requires authentication. This should be returned if you are requesting w/o signing in.
  RESPONSE_FORBIDDEN: 403, # Request is forbidden. This should be returned if your request tries to modify resources of which you are not the owner. equals to HttpResponseForbidden(HttpResponse)
  RESPONSE_NOTFOUND: 404, # Requested resource is not found. equals to HttpResponseNotFound(HttpResponse)
  RESPONSE_METHODNOTALLOWED: 405 # Requested URL does not allow the method of the request. equals to HttpResponseNotAllowed(HttpResponse)
}



```

### Response Failure Code Priority

> Prior specification has the higher priority.

- For all non-allowed requests (X marked in the API table), response with 405 (and any information must not be modified).
- For all requests about article and comment without signing in, response with 401 (and any information must not be modified).
- For all requests about non-existing article and comment, response with 404 (and any information must not be modified).
- For all PUT and DELETE requests from non-author, response with 403 (and any information must not be modified).
- For all invalid json request, response with 400 (and any information must not be modified).

```python
@check_valid_method([GET, POST])
@check_is_authenticated
@check_article_exist
@check_is_permitted
@check_valid_json
def my_view()
  # ...
```

## Detailed http method

> We build code with FBV

| Function | Method | Request Json | Response Json(On Success) | Action | restriction |
| -------- | ------ | ------------ | ------------------------- | ------ | ----------- |


- **signup:POST**
  - Request Json
    - `{'first_name', 'last_name', 'nickname, 'password', 'email', 'tags'}`
  - Response Json
    - Empty(201)
  - Action
    - signup user, put new tags
  - Error Handling
    - 400 on duplicated email
- **signin:POST**
  - Request Json
    - `{'password', 'email'}`
  - Response Json
    - Empty(200)
  - Action
    - signin user
  - Restriction
    - 401 on password & email unmatch
- **signout:GET**
  - Request Json
    - Empty
  - Response Json
    - Empty(204)
  - Action
    - sign out user(204)
  - Restriction
    - 401 on user not auth
- **get_user:GET**
  - Request Json
    - Empty
  - Response Json
    - `{'first_name', 'last_name', 'nickname', 'email', 'interest_tags'}`
  - Action
    - Get User by session-id on cookie
  - Restriction
    - 404 on no user
    - 401 on user not auth
    - 403 on user not permitted
- **get_user:PUT**
  - Request Json
    - `{'firstname', 'lastname', 'nickname', 'interested_tags'}`
  - Response Json
    - Empty(204)
  - Action
    - Modify light-weighted userinfo
  - Restriction
    - 400, 404, 401, 403
- **adpost:GET**
  - Request Json
    - Empty
  - Response Json
    - list consisting of json body of all posts
    - `{ 'id', 'title', 'subtitle', 'thumbnail', 'target_views', 'total_views', 'expiry_date', 'interest_tags' }
  - Action
    - Get all adpost
- **adpost:POST**
  - Request Json
    - `{ ‘title’, ‘subtitle’, ‘content’, 'thumbnail‘, 'image’, ‘ad_link’, ‘target_views’,‘total_views’, 'expiry_date', 'interest_tags'}`
  - Response Json
    - Empty(201)
  - Action
    - create Adpost
  - Restriction
    - 401, 400
- **adpost_by_id:GET**
  - Request Json
    - Empty
  - Response Json
    - `{‘id’, ‘owner_id’, ‘title’, ‘subtitle’, ‘content’, 'thumbnail', ‘image’, ‘ad_link’, ‘closed’, ‘target_views’, ‘total_views’, ‘upload_date’, ‘expire_date’, ‘interest_tags’}`
  - Action
    - Get Adpost by id
  - Restriction
    - 400
- **adpost_by_id:PUT**
  - Request Json
    - `{‘id’, ‘title’, ‘subtitle’, ‘content’, ‘image’, ‘ad_link’, ‘closed’, 'interest_tags'}`
  - Response Json
    - Empty(200)
  - Action
    - Modify light-weighted Adpost info
  - Restriction
    - 401, 400, 404, 403
- **adpost_by_id:DELETE**
  - Request Json
    - Empty
  - Response Json
    - Empty(204)
  - Restriction
    - 401 on user not logged in
    - 400 on decode failed
    - 404 on post not exist
    - 403 on not permitted
- **adpost_by_owner_id:GET**
  - Request Json
    - Empty
  - Response
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost user has uploaded
  - Restriction
    - 404 on user not exist
- **adpost_by_participant_id:GET**
  - Request Json
    - Empty
  - Response
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost user is participating
  - Restriction
    - 404 on user not exist
- **adpost_by_tag:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost which includes the given tag as its tag, sorted by ud, in descending order.
  - Restriction
    - _Default_
- **adpost_by_popularity:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost sorted by `total_views', in descending order
  - Restriction
    - _Default_
- **adpost_by_recent:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost which sorted by `upload_date`, in descending order
  - Restriction
    - _Default_
- **adpost_by_search:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'id', 'title', 'subtitle', 'thumbnail'}, ...]`
  - Action
    - Get a list of adpost which include the given string in `title`, `subtitle`, `content`, sorted by id, in descending order
  - Restriction
    - _Default_
- **adpost_by_usercustom:GET**
  - Request Json
    - Empty
  - Response Json
    - `{ 'tag1': [{'id', 'title', 'subtitle', 'thumbnail'}], 'tag2': [...], ... ]`
  - Action
    - Get a list of adpost which include the given string in `title`, `subtitle`, `content`
  - Restriction
    - If user is **not logged in**, return default usercustom queryset
    - It contains recent, popular, ... arbitary tags
- **adreception:GET**
  - Request Json
    - Empty
  - Response Json
    - `{'views', 'unique_link', 'owner_id', 'article_id'}`
  - Action
    - Get logged in user's Adreception with arguemnt `article_id`
  - Restriction
    - 401 on user not logged in
    - 404 on no adreception correspond to article_id, user_id
- **adreception:POST**
  - Request Json
    - Empty
  - Response Json
    - `{'views', 'unique_link'}`
  - Action
    - Make Adreception with argument `article_id`, `user_id``
  - Restriction
    - 401 on user not logged in
    - 404 on no adpost correspond to article_id
    - 403 on already existing reception(same owner && same adpost)
- **adreception_by_id:GET**
  - Request Json
    - Empty
  - Response Json
    - `{'views', 'unique_link', 'owner_id', 'article_id'}`
  - Action
    - Get Adreception by "adreception_id"
  - Restriction
    - 404 on no Adreception
    - 403 on user not permitted
- **adreception_by_Postid:GET**
  - Request Json
    - Empty
  - Response Json
    - `{'views', 'unique_link', 'owner_id', 'article_id'}`
  - Action
    - Get Adreception by "post", "owner" : if owner is requester and post is same as given id's post, return that reception
  - Restriction
    - 404 on no Adreception
    - 403 on user not permitted
- **adreception_redirection:GET**
  - Request Json
    - Empty
  - Response Json
    - Empty(200)
  - Action
    - Get Adreception by `adreception_id` than redirect to `unique_url`
  - Restriction
    - 410 on adreception is closed
    - 404 on adreception not exist
- **adreception_Out_redirection:GET**
  - Request Json
    - Empty
  - Response Json
    - `{'ad_link' : real_link_to_ad_site}` (200)
  - Action
    - Get random url by 'api/adreception/redirectto=<str:str>', find matching post, if not closed add # of views and return redirect link.
  - Restriction
    - 410 on adreception is closed
    - 404 on adreception not exist
- **tag:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'tag_id', 'content', 'usercount', 'postcount'}, ...]` (201)
  - Action
    - Return a list containing all tag data
  - Restriction
    - 401 on user not logged in
    - 400 on decoding failed
- **tag_search:GET**
  - Request Json
    - Empty
  - Response Json
    - `[{'content'}, ...]`
  - Action
    - Get list of tags which include given string
  - Restriction
    - _Default_
