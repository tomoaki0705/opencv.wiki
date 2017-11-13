Let's decide the program parameter at the run-time and don't hard-code the values

Now, there are several ways to set different behaviour for a single program
1. Hard code the value and modify the source code and then build again.
2. Specify some parameter from highgui window, i.e. keyboard input and mouse click
3. Pass command line parameter such as ```--help``` or ```--type=edge``` and so on


Now option #1 is not changing the behaviour, so I won't discuss about this here.
The option #2 is much useful for choosing the point, and making interaction, and so-on.  On the other hand, mouse clicking isn't really suitable for telling program to "change the edge detection algorithm" or "detect face based on frame difference" and so-on.
Changing the behaviour is

Passing option is quite common way to change the behaviour of the program.

Now, from the program side, you'll get the list of strings, which you have to parse them in the prgoram

There is a cv::CommandLineParser in OpenCV, which helps you to parse the strings to parameters.
There are already many articles which describes about this class, but once again, I'd like to write it down here.


Let's see how it works.  There are plenty of examples in the ```sample``` code in OpenCV.
Here's the part from ```samples\cpp\letter_recog.cpp```

```letter_recog.cpp
    cv::CommandLineParser parser(argc, argv, "{data|../data/letter-recognition.data|}{save||}{load||}{boost||}"
            "{mlp||}{knn knearest||}{nbayes||}{svm||}");
    data_filename = parser.get<string>("data");
    if (parser.has("save"))
        filename_to_save = parser.get<string>("save");
    if (parser.has("load"))
        filename_to_load = parser.get<string>("load");
    if (parser.has("boost"))
        method = 1;
    else if (parser.has("mlp"))
        method = 2;
    else if (parser.has("knearest"))
        method = 3;
    else if (parser.has("nbayes"))
        method = 4;
    else if (parser.has("svm"))
        method = 5;
```

I think it's quite clean and neat enough for a  simple parser, at least to prevent the "re-invention of the wheel"
How to use, you need to define the parameters that the program will accept
That's defined in the following lines

```letter_recog.cpp
    cv::CommandLineParser parser(argc, argv, "{data|../data/letter-recognition.data|}{save||}{load||}{boost||}"
            "{mlp||}{knn knearest||}{nbayes||}{svm||}");
```

Each parameters are separated by ```{}``` in the text of the last option.
So the following text
```
"{data|../data/letter-recognition.data|}{save||}{load||}{boost||}{mlp||}{knn knearest||}{nbayes||}{svm||}"
```
Tells that this program accepts ```data```, ```save```,```load```,```boost```, ```mlp```, ```knn```, ```nbayes``` and ```svm```.
Also, ```knn knearset``` stands that both```knn``` and ```knearest``` stands for same option.
This kind of alias is usefull for ```-h``` and ```--help``` to act same way.

Each parameters has to have a name.  Thus, ```head```like options, i.e. ```head -20 main.cpp```.
