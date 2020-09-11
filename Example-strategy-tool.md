The following text uses an example use case to give an overview of how a solution can be implemented using the Horus Media Server.

The Use Case
-----------

In the scenario of this use case we want to view a number of traffic signs.
We know the locations of the traffic signs and have access to a collection of recordings in that area.
Going through the recordings by manually looking for the traffic signs would be a time consuming process, instead we would prefer to automatically filter images of only the traffic signs.

In this example, we made the following assumptions:
- The sign is oriented opposite the driving direction, facing the driver.
- The car drives on the right-hand side of the road.

The images should clearly show the traffic sign. This would require the image to be taken from the front side of the sign and not too far away. Since we are interested in the traffic sign, the image should be focused on the sign.

Given these assumptions we are going to choose an arbitrary test to select a frame for rendering.
We chose to consider frames whose location is between a minimum and maximum angle relative to the front of the car.

Please note: this test is a stand-in for the decision function of a more complex real-life scenario.

The Strategy
-----------

Here is the strategy we chose to filter the traffic signs:

1. Find the frame of the recordings that is closest to the position of the traffic sign.
2. Verify that the traffic sign is within a certain angle from the frame's position to ensure that the sign is viewed from the front using the chosen test.
3. Render the output image where the sign is centered and cropped and save it to a directory.
4. Find the next frame. in this scenario it will be the previous frame in the same recording, as the recording vehicle was driving towards the sign.
5. Test the angle between the new frame and the location of the sign. If the test accepts the frame, render the image and continue to the next frame.
6. This cycle continues until a frame fails the test: falling outside the specified angles.

These steps can be repeated with a different target location to get images from the other locations.

The Python Script
-----------

The implementation of the presented strategy can be seen [here](https://github.com/horus-view-and-explore/horus-media-client/blob/master/horus_media_examples/example_strategy.py).

**Warning:**
> * The script is a command line tool, it requires an installation of the Horus Media Server.
> * The Horus Media Server has to be running and successfully configured.
> * You might have to update the parameters of the example depending on the recordings available on your system.

The tool can be launched with this command:
```
python3 -m horus_media_examples.example_strategy --help
```

Below is an example of a search command:

```
python3 -m horus_media_examples.example_strategy 4.478295,51.923927,44.19 --path D:/recordings/output_images/ --clipping 15 45 --mode spherical --size 256 1024 --distance 7
```

The command is structured as follows:
```
python3
-> example strategy file
-> target location in lon,lat,alt
-> path where rendered images are saved
-> target location should be between 15-45 degrees
-> spherical image render mode
-> size of rendered image
-> maximum distance from target location
```

## Usage

See `python3 -m horus_media_examples.example_strategy --help` for extended option list

## Samples
```
python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19  -r 21 --path=C:\Users\my_user\output\ --clipping 15 200 --db-password=horusweb

python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19 "(4.486649, 51.895750, 47.28)" --clipping 15 200

python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19  --db-password=horusweb --db-host=192.168.99.100

python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19  --clipping 15 200 --mode spherical --size 512 2048

python3 -m horus_media_examples.example_strategy 4.478738,51.922983,44.19  --mode orthographic --size 4096 2048 --geom-width 6 --geom-height 2 --geom-dist 4 --geom-shift 0
```