The C library function char *ctime(const time_t *timer) returns a string representing the localtime based on the argument timer. The returned string has the following format: Www Mmm dd hh:mm:ss yyyy. Here Www is the weekday, Mmm the month in letters, dd the day of the month, hh:mm:ss the time and yyyy the year.

Below is the program to display current date and time.

#include<time.h> is used for time and ctime function and time_t datatype.
![image](https://user-images.githubusercontent.com/43105907/160050406-9ce6d7f0-c8a7-44d5-b08e-ac78e01e2877.png)
![image](https://user-images.githubusercontent.com/43105907/160050475-94e53433-e734-4ab9-880a-4055e199dbb3.png)
