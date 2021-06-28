This is a very rough Database schema you can paste into https://dbdiagram.io/ to view. Else I will make prettier by turn in time.

# State
  * id int [pk, increment]
  * name varchar
  * created_at timestamp
  * updated_at timestamp
 
 
# City
   * id int [pk, increment]
   * name varchar
   * state_id int
   * created_at timestamp
   * updated_at timestamp

 
# Table users
  * id int [pk, increment] // auto-increment
  * username varchar
  * driving boolean
  * created_at timestamp
  * updated_at timestamp
  * current_city int
  * about varchar

# Table vehicles
  * id int [pk, increment]
  * make string
  * model string
  * storage float
  * owner int
  * color string
  * miles float
  * fuel_type string
  * fuel_tank float
  * engine string
  * transmission string

Table list_types
  * id int [pk, increment]
  * name varchar
  * description text
  * color string

# Table lists
  * id int [pk, increment]
  * name varchar
  * list_type int 
  * owner int
  * notes text

# Table items
  * id int [pk, increment]
  * name varchar
  * list_id int
  * notes text
  * due_date datetime

# Table shares
  * id int [pk, increment]
  * list_id int
  * authorized int

# Table trips
  * id int [pk, increment]
  * vehicle_id int 
  * start_city int
  * end_city int
  * distance float
  * description text

# Table stops
  * id int [pk, increment]
  * trip_id int
  * city_id int
  * notes text

# Table photos
  * id int [pk, increment]
  * url text
  * trip_id int
  * stop_id int

# Table companions
  * id int [pk, increment]
  * trip_id int
  * companion_id int

# Table comments 
  * id int [pk, increment]
  * title varchar
  * body varchar
  * trip_id int
  * stop_id int
  * photo_id int
  * author int


# Table Relationships
  * > many-to-one
  * < one-to-many
  * - one-to-one

Ref: users.current_city > cities.id
Ref: cities.state_id > states.id
Ref: vehicles.owner > users.id
Ref: lists.list_type > list_types.id
Ref: lists.owner > users.id
Ref: items.list_id > lists.id
Ref: shares.list_id > lists.id
Ref: shares.authorized > users.id
Ref: stops.city_id > cities.id
Ref: trips.vehicle_id > vehicles.id
Ref: trips.start_city > cities.id
Ref: trips.end_city > cities.id
Ref: stops.trip_id > trips.id
Ref: photos.trip_id > trips.id
Ref: photos.stop_id > stops.id
Ref: companions.trip_id > trips.id
Ref: companions.companion_id > users.id
Ref: comments.trip_id > trips.id
Ref: comments.stop_id > stops.id
Ref: comments.photo_id > photos.id
Ref: comments.author > users.id