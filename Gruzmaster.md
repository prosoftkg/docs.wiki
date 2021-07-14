# Tables
## Zakaz
* `address` varchar 255
* `phone` varchar 20
* `lat` float //starting point
* `lng` float
* `paytype` tinyint //1 cash, 2 card
* `note` varchar 500
* `status` //1 created, 2 accepted, 3 in progress, 4 completed, 5 canceled
* `should_start_at`
* `started_at`
* `finished_at`
* `duration` smallint //in minutes
* `created_by`
* `created_at`
* `updated_at`
* `canceled_at`

## Serviceman
* `user_id`
* `rating` float
* `balance` int
* `on_shift` tinyInt //1 working today, 2 not
* `on_duty` tinyInt //1 completing zakaz right now, 2 not
* `type_id` //service_type
* `note` //plate_number etc


## Service_type
* `title`
* `description` varchar 255
* `price` //per hour
* `parent_id` tinyInt //select between group (small, medium, big)
* `additional` bool //if can be an additional service
* `note` varchar 500

## zakaz_service_type //created by orderer
* `zakaz_id`
* `service_type_id`
* 

## Performance //created when servicemen accept zakaz
* `zakaz_id`
* `zakaz_service_type_id`
* `serviceman_id`
* `started_at`
* `finished_at`
* `duration` smallInt // in minutes
* `price` //per hour, copied from `service_type`
* `total_price`

## Rating
* `zakaz_id`
* `performance_id`
* `rate` float
* `note` varchar 255
* `created_by`
* `created_at`

## Destination
* `zakaz_id`
* `address` varchar 255
* `note` varchar 255
* `lat`
* `lng`
* `priority` tinyInt
* `arrived_at`
* `canceled_at`

## User
* `phone` varchar 20
* `name`
* `img`


## Address (user favorite addresses)
* `user_id`
* `title` 
* `address`
* `lat`
* `lng`
* `priority`


