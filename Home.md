### Introduction ###

This repository contains a Gazebo world plugin used to simulate an underwater environment.

Through this plugin you can simulate: 
 - Buoyancy
 - Viscous drag
 - Ocean currents


### Example ###

This is a simple world file example to test the world plugin.

    <?xml version="1.0" ?>
    <sdf version="1.4">
        <world name="underwater">
            <model name="simple_box">
                <pose>0 0 0 0 0 0</pose>
                <static>false</static>
                <link name="simple_box_link">
                    <inertial>
                        <mass>10</mass>
                    </inertial>
                    <collision name="collision">
                        <geometry>
                            <box>
                                <size>1 1 1</size>
                            </box>
                        </geometry>
                    </collision>
                    <visual name="visual">
                        <geometry>
                            <box>
                                <size>1 1 1</size>
                            </box>
                        </geometry>
                    </visual>
                </link>
            </model>
            <plugin name="underwater" filename="libgazebo_underwater.so">
                <model_name>simple_box</model_name>
                <link_name>simple_box_link</link_name>
                <fluid_velocity>0.1 0 0</fluid_velocity>
                <drag_coefficient>5 5 5</drag_coefficient>
                <center_of_buoyancy>0 0 0.4</center_of_buoyancy>
                <buoyancy>150</buoyancy>
            </plugin>
        </world>
    </sdf>

Save the code in a file **(box.world)** and run Gazebo with:

    gazebo --verbose box.world




