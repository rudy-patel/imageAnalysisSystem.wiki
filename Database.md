### Tables
#### `user`
| id  |  name | email  |  password |
|---|---|---|---|
|  the user id |  the user's name | the user's email  | the user's password  |

#### `event`
| id  |  user_id | camera_id  |  type | timestamp |
|---|---|---|---|---|
|  the event id |  the corresponding user id | the corresponding camera id  | the type of event/notification | the time at which this occurred |

#### `camera`
| id  |  user_id | name  |  status | mode |
|---|---|---|---|---|
|  the camera id |  the corresponding user id | the name of the camera | the current status of the camera (online/offline) | the current mode of the camera (facial/fault) |