# Welcome to the Just Another Trail Map wiki!

## RESTful API

+ [GET /](#main)
+ [GET /logout](#logout)
+ [GET /newuser](#newuser)    
+ [POST /adduser](#adduser)
+ [GET /login](#loginx)
+ [GET /trails/*](#trails)
+ [GET /gettrail](#gettrail)
+ [GET /images/*](#images)
+ [POST /addtrail](#addtrail)

**GET /**<a name="main"></a>

Request

    GET / HTTP/1.1
    Host: localhost:3000
    Cookie: username=user; password=pass

Response

    HTTP/1.1 200 OK
    content-type: text/html; charset=utf-8

    <!DOCTYPE html><html>......</html>

**GET /logout**<a name="logout"></a>

Request

    GET /logout HTTP/1.1
    Host: localhost:3000
    Cookie: username=user; password=pass

Response

    HTTP/1.1 200 OK
    set-cookie: username=; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT
    set-cookie: password=; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT
    content-type: text/html; charset=utf-8

    <!DOCTYPE html><html>......</html>

**GET /newuser**<a name="newuser"></a>    

Request

    GET /newuser HTTP/1.1    
    Host: localhost:3000

Response

    HTTP/1.1 200 OK
    content-type: text/html; charset=utf-8

    <!DOCTYPE html><html>......</html>

**POST /adduser**<a name="adduser"></a>

Request

    POST /adduser HTTP/1.1
    Host: localhost:3000
    X-Requested-With: XMLHttpRequest

    username=newuser&password=newuserpass&fullname=FirstName+LastName&country=
    USA&state=OR&city=Portland&email=user@email.com

Response

    HTTP/1.1 200 OK
    set-cookie: username=newuser; Path=/
    set-cookie: password=newuserpass; Path=/
    content-type: application/json

    {"status":"ok"}

    {"status":"notok","msg":"Error Message"}

**GET /login**<a name="loginx"></a>

Request

    GET /login?username=user&password=pass HTTP/1.1
    Host: localhost:3000
    X-Requested-With: XMLHttpRequest
    Cookie: username=user; password=pass
    Connection: keep-alive

Response

    HTTP/1.1 200 OK
    content-type: application/json

    {"status":"notok","msg":"Password and username didn't match"}

    {"status":"ok"}

**GET /trails/***<a name="trails"></a>

Request

    GET /trails/55934dbfdcbc5f933a4e6fd7 HTTP/1.1
    Host: locahost:3000

Response

    HTTP/1.1 200 OK
    content-type: text/html; charset=utf-8

    <!DOCTYPE html><html>......</html>

**GET /gettrail**<a name="gettrail"></a>

Request

    GET /gettrail?id=55934dbfdcbc5f933a4e6fd7 HTTP/1.1
    Host: localhost:3000
    X-Requested-With: XMLHttpRequest

Response

    HTTP/1.1 200 OK
    content-type: application/json

    {
        "status": "ok",
        "data": {
            "GetTrailResponse": [
                {
                    "type": "TrailInfo",
                    "date": "2015-05-29T18:56:25-07:00",
                    "trailname": "Trail name",
                    "locationname": "Columbia River Gorge",
                    "description": "Description"
                },
                {
                    "type": "LocationCollection",
                    "locations": [
                        {
                            "timestamp": "2015-05-29T18:56:25-07:00",
                            "loc": {
                                "type": "Point",
                                "coordinates": [
                                    "-121.06577",
                                    "48.59053",
                                    "0"
                                ]
                            }
                        },
                        {
                            "timestamp": "2015-05-29T18:56:25-07:00",
                            "loc": {
                                "type": "Point",
                                "coordinates": [
                                    "-123.07203",
                                    "49.58619",
                                    "0"
                                ]
                            }
                        }
                    ]
                },
                {
                    "type": "PictureCollection",
                    "pictures": [
                        {
                            "trailid": "55934dbfdcbc5f933a4e6fc6",
                            "imageid": "55934dbfdcbc5f933a4e6fdf",
                            "timestamp": "2015-05-29T18:56:25-07:00",
                            "filename": "trail.jpg",
                            "picturename": "Trail head",
                            "description": "Nice picture.",
                            "loc": {
                                "type": "Point",
                                "coordinates": [
                                    "-123.06628",
                                    "48.59005",
                                    "0"
                                ]
                            },
                            "_id": "55934dbfdcbc5f933a4e6fe0"
                        }
                    ]
                }
            ]
        }
    }

**GET /images/***<a name="images"></a>

Request

    GET /images/55934dbfdcbc5f933a4e6fdf HTTP/1.1
    Host: localhost:3000

Response

    HTTP/1.1 200 OK
    Content-Type: image/gif
    Transfer-Encoding: chunked

    binary-image-file

**POST /addtrail**<a name="addtrail"></a>

Request

    POST /addtrail HTTP/1.1
    Host: localhost:3000

    {
        "newtrail": [
            {
                "type": "TrailInfo",
                "access": "public",
                "date": "2015-06-02T18:27:05-07:00",
                "trailname": "Trail name",
                "locationname": "Columbia River Gorge",
                "description": "Description"
            },
            {
                "type": "UserInfo",
                "username": "user",
                "password": "pass"
            },
            {
                "type": "LocationCollection",
                "locations": [
                    {
                        "timestamp": "2015-06-02T18:25:31-07:00",
                        "loc": {
                            "type": "Point",
                            "coordinates": [
                                -123.78535089,
                                48.50571864,
                                88
                            ]
                        }
                    }
                ]
            },
            {
                "type": "PictureCollection",
                "pictures": [
                    {
                        "timestamp": "2015-06-02T18:24:01-07:00",
                        "filename": "img_20150702_182353.jpg",
                        "picturename": "Picture name",
                        "description": "Description",
                        "loc": {
                            "type": "Point",
                            "coordinates": [
                                -122.78526498,
                                45.50639669,
                                118
                            ]
                        },
                        "file": "base64encodedImageFle"
                    }
                ]
            }
        ]
    }

Response

    HTTP/1.1 200 OK
    content-type: application/json

    {"status":"notok","msg":"Wrong password"}

    {"status":"ok","msg":"The new trail was successfully added to db.","trailid":"5595e73eb413c9207619f353"}

----------------------------------------------------------------

## Database

    users
    {
            "_id" : ObjectId("557a5d53258163a6b9dca8bb"),
            "city" : "Portland",
            "country" : "USA",
            "fullname" : "FirstName LastName",
            "joindate" : "2015-06-02T18:24:01-07:00",
            "password" : "pass",
            "role" : "user",
            "state" : "OR",
            "username" : "user"
    }

    trails
    {
            "userid" : ObjectId("557a5d53258163a6b9dca8bb"),
            "access" : "public",
            "date" : "2015-05-28T18:27:46-07:00",
            "trailname" : "Trail name",
            "location" : "Columbia River Gorge",
            "description" : "Description",
            "_id" : ObjectId("55909f15fc0a60ad133b1924")
    }

    locations
    {
            "trailid" : ObjectId("558b83ea66f2625b38fa37e6"),
            "timestamp" : "2015-05-24T20:26:07-07:00",
            "loc" : {
                    "type" : "Point",
                    "coordinates" : [
                            -123.78687875,
                            45.50428427,
                            78
                    ]
            },
            "_id" : ObjectId("558b83ea66f2625b38fa37f1")
    }

    pictures
    {
            "trailid" : ObjectId("55909f15fc0a60ad133b1924"),
            "imageid" : ObjectId("55909f16fc0a60ad133b1a27"),
            "timestamp" : "2015-05-28T18:03:26-07:00",
            "filename" : "img_20150628_180300.jpg",
            "picturename" : "Picture name",
            "description" : "Description",
            "loc" : {
                    "type" : "Point",
                    "coordinates" : [
                            -122.78984575,
                            45.50201667,
                            61
                    ]
            },
            "_id" : ObjectId("55909f16fc0a60ad133b1a28")
    }

    images
    {
        "_id": ObjectId("5588b3195f6b41b862f32e6b"),
        img": base64EncodedImage
    }
