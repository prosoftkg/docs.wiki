# Tables
## Zakaz
* `address` varchar 255
* `phone` varchar 20
* `lat` float //starting point
* `lng` float
* `paytype` tinyint
* `note` varchar 500
* `should_start_at`
* `status` //0 created, 1 in progress, 2 completed, 3 canceled
* `started_at`
* `finished_at`
* `duration` smallint 4
* `created_by`
* `created_at`
* `updated_at`
* `canceled_at`
* `canceled_by`

## Serviceman
* `user_id`
* `rating` float
* `balance` int
* `on_shift` bool
* `type_id`
* `note` \\plate_number etc


## Service_types
* `title`
* `price`

## Rating
* `zakaz_id`
* `serviceman_id`
* `rate` float
* `note` varchar 255
* `created_by`
* `created_at`

## Destination
* `address` varchar 255
* `note` varchar 255
* `lat`
* `lng`
* `zakaz_id`
* `priority` tinyInt 2
* `arrived_at`
* `canceled_at`

## User
* `phone` varchar 20

## Address (user favorite addresses)
* `user_id`
* `title` 
* `address`
* `lat`
* `lng`
* `priority`


