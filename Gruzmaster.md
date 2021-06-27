# Tables
## Zakaz
* `created_by`
* `created_at`
* `updated_at`
* `address` varchar 255
* `lat` float //starting point
* `lng` float
* `paytype` tinyint
* `note` varchar 500
* `should_start_at`
* `started_at`
* `finished_at`
* `duration` smallint 4
* `canceled_at`
* `canceled_by`
* `phone` varchar 20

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
* `address`
* 

