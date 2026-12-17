Functions defined for convenience in the `.bashrc`:

- `sauce`: sources ROS and all other workspaces (if they exist) from any folder.
- `killros`: stop all ROS processes running in the container, including `zenoh` and the ROS 2 daemon. 
- `send_map [map_name] [user@]<car_name | ip>`: Send a map from one car to another. By default, it will try and send map `latest` and assumes user is `race_crew`. Passing a car name is only possible if connected to the Project Based Learning Netbird networking platform.
- `edit_map [map_name]`: edit a map in the NoVNC container container directly. By default it will try to edit the map `latest`. 