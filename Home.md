Welcome to the Hack 4 Good Jobs API Documentation. This API is used by the [Hack 4 Good Workforce Development Project](https://hack4goodsgf.com/projects/workforce/).

<a name="top">Table of Contents</a>

* <a href="#introduction">Introduction</a>
* <a href="#apiDashboard">API Dashboard</a>
* <a href="#apiEvents">API Endpoint: Events</a>
* <a href="#apiJobs">API Endpoint: Jobs</a>

## <a name="introduction">Introduction</a>

This API provides sample job listings and job-related events.

## <a name="apiDashboard">API Dashboard</a>

Browse to the [API Dashboard](https://jobs.api.sgf.dev/) to create an account and obtain your API token.

![API Dashboard](https://imgur.com/sbe5t0m.jpg)

**API Token**
Each account will receive a unique token. Create multiple accounts if you need additional tokens.

**Webhook URL**
Provide a URL if you would like to receive notifications when new Job records or Event records are added.

**Webhook Last Called**
The last time we attempted to call your webhook and notify you of new Jobs or Events

**Webhook Secret** _(safe to ignore)_
The secret we used to sign the token payload. Read [how signing requests work](https://github.com/spatie/laravel-webhook-server#how-signing-requests-works) if you would like to understand how the payload is signed so you can verify the signature.


## <a name="apiEvents">API Endpoint: Events</a>

The URI is `api/event`

The endpoint returns all events

### Request

The only allowed HTTP method is GET.

***

#### Parameters

<table border="1">
  <tr font="bold">
    <th>Name</th>
    <th>Description</th>
    <th>Required</th>
  </tr>
  <tr>
    <td>id</td>
    <td>Event ID</td>
    <td>no</td>
  </tr>
</table>

### Response

***

A lay description of the response followed by more technical details.

JSON Output Documentation

<table>
  <tr font="bold">
    <th>Key</th>
    <th>JSON type</th>
    <th>Description</th>
  </tr>
</table>

### Example

***

**Example HTTP request header**

    Example.

**Example HTTP response header**

`Content-Type: application/json
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59`

**Example HTTP response content**

```{
    "data": [
        {
            "id": 1,
            "date_begin": "2020-01-23 11:42:36",
            "date_end": "2020-01-23 11:42:36",
            "date_expires": null,
            "title": "Mosciski-Hauck Hiring Event",
            "location": {
                "id": 77,
                "name": "Stoltenberg-Brekke",
                "street": "38585 Taurean Points Apt. 939",
                "city": "Buddyberg",
                "state": "OK",
                "zipcode": "81046",
                "created_at": "2019-10-31T12:37:04.000000Z",
                "updated_at": "2019-10-31T12:37:04.000000Z"
            },
            "event_id": 16753,
            "description": "Laboriosam voluptatem vero fugit excepturi. Aut aut ut et recusandae ut rerum quo. Quo sit ad voluptate laboriosam perspiciatis.",
            "phone": "+1-539-359-1792",
            "email": "cleo.ankunding@abernathy.com",
            "cost": 50,
            "url": "https://hack4goodsgf.com/projects/workforce/?event=16753",
            "url_image": "https://hack4goodsgf.com/projects/workforce/?event_image=16753",
            "created_at": "2019-10-31T12:37:05.000000Z",
            "updated_at": "2019-10-31T12:37:05.000000Z"
        },
        ...
    ],
    "links": {
        "self": "/api/event"
    }
}
```

## <a name="apiJobs">API Endpoint: Jobs</a>

The URI is `api/job`

The endpoint returns all jobs

### Request

The only allowed HTTP method is GET.

***

#### Parameters

<table border="1">
  <tr font="bold">
    <th>Name</th>
    <th>Description</th>
    <th>Required</th>
  </tr>
  <tr>
    <td>id</td>
    <td>Job ID</td>
    <td>no</td>
  </tr>
</table>

### Response

***

A lay description of the response followed by more technical details.

JSON Output Documentation

<table>
  <tr font="bold">
    <th>Key</th>
    <th>JSON type</th>
    <th>Description</th>
  </tr>
</table>

### Example

***

**Example HTTP request header**

    Example.

**Example HTTP response header**

`Content-Type: application/json
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 59`

**Example HTTP response content**

```{
    "data": [
        {
            "id": 1,
            "date_posted": "2019-10-10",
            "date_updated": "2019-10-31",
            "date_expires": "2019-10-09",
            "employer_id": 40,
            "employer": {
                "id": 40,
                "name": "Heidenreich Ltd",
                "category": "Virtual actuating superstructure",
                "naics": 965152,
                "created_at": "2019-10-31T12:37:03.000000Z",
                "updated_at": "2019-10-31T12:37:03.000000Z"
            },
            "locations": {
                "data": [
                    {
                        "id": 51,
                        "name": "Lowe Inc",
                        "street": "78955 Beatty Glen",
                        "city": "North Murraymouth",
                        "state": "NM",
                        "zipcode": "80335",
                        "created_at": "2019-10-31T12:37:03.000000Z",
                        "updated_at": "2019-10-31T12:37:03.000000Z"
                    },
					...
                ],
                "links": {
                    "self": "/api/location"
                }
            },
            "title": "Welding Machine Operator",
            "job_id": 720237,
            "pay_rate": "$25,000 per year",
            "data_source": "Hack 4 Good Springfield",
            "data_site": "hack4goodsgf.com",
            "url": "https://hack4goodsgf.com/projects/workforce/?job=720237",
            "fake": 1,
            "created_at": "2019-10-31T12:37:03.000000Z",
            "updated_at": "2019-10-31T12:37:03.000000Z"
        },
		... 
    ],
    "links": {
        "self": "/api/job"
    }
}
```


<a href="#top">⇡ top</a>