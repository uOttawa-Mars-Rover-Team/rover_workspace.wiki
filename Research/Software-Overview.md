Here is a software architecture proposal

![software2.dot.svg](uploads/590831615d6d1172baaa08dc01824969/software2.dot.svg)

Made with graphviz

``` dot
digraph software {
    captain [shape="doublecircle"];
    node[shape="oval"];
    camera, joystick, imu, gps, lidar [style=filled];

    navigation -> captain [label="map info (obstacles, balls),\npotentially want to look into\nexisting solutions"];
    captain -> motor_translater [label="relative\n(x,y) coordinate"];
    motor_translater -> motors [label="pwm values"];
    joystick -> captain;
    gps -> navigation;
    imu -> navigation;
    camera -> image_recognition;
    image_recognition -> autonomous_traversal [label="ball detection\n(x, y camera frame)"];
    lidar -> autonomous_traversal;
    autonomous_traversal -> navigation [label="ball data\n(x, y relative to the rover)"];
}
```