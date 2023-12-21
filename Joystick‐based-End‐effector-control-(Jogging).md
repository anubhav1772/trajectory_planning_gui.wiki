#### Parameters Initialization:

##### qnode.hpp
```
typedef struct
  {
    public:
      int linear_button;
      int angular_button;
      std::map<std::string, int> axis_linear;
      std::map<std::string, double> scale_linear;
      std::map<std::string, int> axis_angular;
      std::map<std::string, double> scale_angular;
  } Joystick;

const std::string joy_name = "ps4";
std::map<std::string, Joystick> joy_map_;
```
##### qnode.cpp
```
joy_map_[joy_name].linear_button  =  int(joy_param_list["linear_button"]);
joy_map_[joy_name].angular_button =  int(joy_param_list["angular_button"]);

std::map<std::string, int> axis_linear;
axis_linear.insert(std::pair<std::string, int>("x", int(joy_param_list["axis_linear"]["x"])));
axis_linear.insert(std::pair<std::string, int>("y", int(joy_param_list["axis_linear"]["y"])));
axis_linear.insert(std::pair<std::string, int>("z", int(joy_param_list["axis_linear"]["z"])));
    
joy_map_[joy_name].axis_linear = axis_linear; 

std::map<std::string, double> scale_linear;
scale_linear.insert(std::pair<std::string, double>("x", double(joy_param_list["scale_linear"]["x"])));
scale_linear.insert(std::pair<std::string, double>("y", double(joy_param_list["scale_linear"]["y"])));
scale_linear.insert(std::pair<std::string, double>("z", double(joy_param_list["scale_linear"]["z"])));
    
joy_map_[joy_name].scale_linear = scale_linear;

std::map<std::string, int> axis_angular;
axis_angular.insert(std::pair<std::string, int>("x", int(joy_param_list["axis_angular"]["x"])));
axis_angular.insert(std::pair<std::string, int>("y", int(joy_param_list["axis_angular"]["y"])));
axis_angular.insert(std::pair<std::string, int>("z", int(joy_param_list["axis_angular"]["z"])));
    
joy_map_[joy_name].axis_angular = axis_angular; 

std::map<std::string, double> scale_angular;
scale_angular.insert(std::pair<std::string, double>("x", double(joy_param_list["scale_angular"]["x"])));
scale_angular.insert(std::pair<std::string, double>("y", double(joy_param_list["scale_angular"]["y"])));
scale_angular.insert(std::pair<std::string, double>("z", double(joy_param_list["scale_angular"]["z"])));
    
joy_map_[joy_name].scale_angular = scale_angular;
```
##### Callback function
```
void QNode::joy_frame_state_cb(const sensor_msgs::Joy::ConstPtr& joy_msg)
  {
    ROS_INFO("Joystick Tool Control");
    // position
    //  x - axis 4 (UP +1, DOWN -1)
    //  y - axis 3 (LEFT +1, RIGHT -1)
    //  z - axis 5 (1{UP} -> -1{DOWN})
       
    // orientation
    //  x - axis 1 (UP +1, DOWN -1)
    //  y - axis 0 (LEFT +1, RIGHT -1)
    //  z - axis 2 (1{UP} -> -1{DOWN})
    
    trajectory_planning_gui::JogFrame msg;
    msg.header.stamp = ros::Time::now();
    // msg.header.frame_id = frame_id_;
    msg.header.frame_id = frame_id_;
    msg.group_name = group_name_;
    msg.link_name = target_link_;
    
    // Position jogging
    if(joy_msg->buttons[joy_map_[joy_name].linear_button])
    {      
      msg.linear_delta.x = joy_map_[joy_name].scale_linear["x"] * joy_msg->axes[joy_map_[joy_name].axis_linear["x"]];
      msg.linear_delta.y = joy_map_[joy_name].scale_linear["y"] * joy_msg->axes[joy_map_[joy_name].axis_linear["y"]];
      msg.linear_delta.z = joy_map_[joy_name].scale_linear["z"] * joy_msg->axes[joy_map_[joy_name].axis_linear["z"]];
      
      // ROS_INFO_STREAM("Linear X: "<<msg.linear_delta.x<<" Linear Y: "<<msg.linear_delta.y<<" Linear Z: "<<msg.linear_delta.z);
    }
    
    // Orientation jogging
    if(joy_msg->buttons[joy_map_[joy_name].angular_button])
    {
      msg.angular_delta.x = joy_map_[joy_name].scale_angular["x"] * joy_msg->axes[joy_map_[joy_name].axis_angular["x"]];
      msg.angular_delta.y = joy_map_[joy_name].scale_angular["y"] * joy_msg->axes[joy_map_[joy_name].axis_angular["y"]];
      msg.angular_delta.z = joy_map_[joy_name].scale_angular["z"] * joy_msg->axes[joy_map_[joy_name].axis_angular["z"]];
    }

    // Publish only if the all command are not equal zero
    // Not good, we need to compare slider value by some way...
    if (msg.linear_delta.x != 0 || msg.linear_delta.y != 0 || msg.linear_delta.z != 0 ||
        msg.angular_delta.x != 0 || msg.angular_delta.y != 0 || msg.angular_delta.z != 0)
    {
      jog_frame_pub_.publish(msg);
    }
    return;
  }
```