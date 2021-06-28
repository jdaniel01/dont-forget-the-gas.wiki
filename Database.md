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

 
# User
  * id int [pk, increment] // auto-increment
  * username varchar
  * driving boolean
  * created_at timestamp
  * updated_at timestamp
  * current_city int
  * about varchar

# Vehicle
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

# List Type
  * id int [pk, increment]
  * name varchar
  * description text
  * color string

# List
  * id int [pk, increment]
  * name varchar
  * list_type int 
  * owner int
  * notes text

# Item
  * id int [pk, increment]
  * name varchar
  * list_id int
  * notes text
  * due_date datetime

# Share
  * id int [pk, increment]
  * list_id int
  * authorized int

# Trip
  * id int [pk, increment]
  * vehicle_id int 
  * start_city int
  * end_city int
  * distance float
  * description text

# Stop
  * id int [pk, increment]
  * trip_id int
  * city_id int
  * notes text

# Photo
  * id int [pk, increment]
  * url text
  * trip_id int
  * stop_id int

# Companion
  * id int [pk, increment]
  * trip_id int
  * companion_id int

# Comment 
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

* users.current_city > cities.id
* cities.state_id > states.id
* vehicles.owner > users.id
* lists.list_type > list_types.id
* lists.owner > users.id
* items.list_id > lists.id
* shares.list_id > lists.id
* shares.authorized > users.id
* stops.city_id > cities.id
* trips.vehicle_id > vehicles.id
* trips.start_city > cities.id
* trips.end_city > cities.id
* stops.trip_id > trips.id
* photos.trip_id > trips.id
* photos.stop_id > stops.id
* companions.trip_id > trips.id
* companions.companion_id > users.id
* comments.trip_id > trips.id
* comments.stop_id > stops.id
* comments.photo_id > photos.id
* comments.author > users.id