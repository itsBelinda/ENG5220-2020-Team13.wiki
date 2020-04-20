This page highlights the structure employed for defining virtual fences.

# Fences
Fences are defined according to the following hierarchical structure:

![Fence, RoundFence and PolyFence structure.](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/Fence_Structure.png)

This was done due to each device account possessing numerous virtual fences. With respect to the implementations:

* Fence.h / .cpp defines common attributes i.e. whether the fence is regarded as being safe (the device can be removed), times, and the name.

* RoundFence.h / .cpp defines a circular virtual fence around a centre point (latitude, longitude and radius). It does not however take into account the curvature of Earth.

* PolyFence.h / .cpp defines polygon fences with numerous points. The implementation is based on the work published on [Determining Whether A Point Is Inside A Complex Polygon](http://alienryderflex.com/polygon/?fbclid=IwAR1iLUkzQZnRRCWvPyUjvrYXU6W259FduDmq8NhDPSHMaUAtOmUnE_HEoAA) - which, once again, does not consider the curvature of the Earth.

Each instance is responsible for serialising JSON elements that represent the fence (sub-classes), first invoke the super-class serialisation then build on this in the extended (overridden) functions. However, they are created using the [AccountBuilder](https://github.com/itsBelinda/ENG5220-2020-Team13/wiki/Account-Management).

**It should be noted that not taking the curvature into consideration only affects extremely large fences (areas larger than Texas).**

## Fence.h / .cpp
Not only does the Fence super-class define common attributes, but it also handles common operations such as determining whether the device needs to be present in the fence at a given time.

```cpp
bool Fence::isInTime(const std::time_t &time) {

    // Extract information from system time.
    std::tm time_tm = *std::localtime(&time);
    auto iter = week.find(time_tm.tm_wday);

    // Check if time information exists.
    if (iter == week.end()) {
        return true;
    } else if (iter->second.empty()) {
        return true;
    }

    // Iterate through days list of from and to times.
    auto &dayTimes = iter->second;
    for (const std::pair<std::tm, std::tm> &dayTime : dayTimes) {

        // If time is before from time, we are not present.
        if (time_tm.tm_hour < dayTime.first.tm_hour) {
            return false;
        } else if (time_tm.tm_hour == dayTime.first.tm_hour) {
            if (time_tm.tm_min < dayTime.first.tm_min) {
                return false;
            }
        }

        // If the time is after the to time, we are not present.
        if (time_tm.tm_hour > dayTime.second.tm_hour) {
            return false;
        } else if (time_tm.tm_hour == dayTime.second.tm_hour) {
            if (time_tm.tm_min > dayTime.second.tm_min) {
                return false;
            }
        }
    }

    // By default the user is within the fence.
    return true;
}
```
This is achieved by comparing the current time of the device (using ```*std::localtime(&time);```)  against the serialised times represented by the ```const std::map<int, std::vector<std::pair<std::tm, std::tm>>> &week```, where a day (the map key) maps onto a vector containing the starting and ending times (```std::pair<std::tm, std::tm>```). Moreover, in the event the said Fence map is empty, the function returns true (indicating that the device is indeed present in the fence at that particular time).

## RoundFence.h / .cpp
As stated, the round fence represents the fence defined around some coordinate (latitude, longitude). Thus, a determining whether the device is geographically located within can be achieved using simple geometry:

```cpp
bool RoundFence::isInLocation(std::pair<double, double> &latLng)
{
    double distance = std::sqrt((latLng.first - this->longitude) * (latLng.first - this->latitude)
                                + (latLng.second - this->longitude) * (latLng.second - this->longitude));
    return distance <= radius;
}
```
Where the ```std::pair<double, double> &latLng``` represents the device coordinates (```latLng.first``` and ```latLng.second``` represent the latitude and longitude, respectively); passed by the Monitor.h / Monitor.cpp (monitor thread).

## PolyFence.h / .cpp
Finally, polygon fences are represented using a vector of pairs i.e. ```std::vector<std::pair<double, double>> coordinates```; where each pair represents coordinates as follows: 
* ```latLng.first``` and ```latLng.second``` represent the latitude and longitude, respectively.

### Implementation
With respect to the implementation of the algorithm as posited on [Determining Whether A Point Is Inside A Complex Polygon](http://alienryderflex.com/polygon/?fbclid=IwAR1iLUkzQZnRRCWvPyUjvrYXU6W259FduDmq8NhDPSHMaUAtOmUnE_HEoAA), suggested optimisations have been taken into account. Thus, constants associated with the fence are calculated prior to monitoring being carried out i.e. during the initialisation phase of the device. The following code snippet posits the manner by which this is achieved:

```cpp
void PolyFence::calculateFenceConstants()
{

    // Clear the constants for recalculation.
    constants.clear();
    multiples.clear();

    // If the coordinates are empty, nothing can be done.
    if (coordinates.empty()) {
        return;
    }

    // Calculate poly fence constants.
    unsigned long i, j = coordinates.size() - 1;
    for (i = 0; i < coordinates.size(); ++i) {
        if (coordinates[i].second == coordinates[j].second) {
            constants.push_back(coordinates[i].first);
            multiples.push_back(0);
        } else {
            constants.push_back(coordinates[i].first
                                - (coordinates[i].second * coordinates[j].first)
                                  / (coordinates[j].second - coordinates[i].second)
                                + (coordinates[i].second * coordinates[i].first)
                                  / (coordinates[j].second - coordinates[i].second));
            multiples.push_back((coordinates[j].first - coordinates[i].first)
                                / (coordinates[j].second - coordinates[i].second));
        }
        j = i;
    }
}
```
Where determining whether or not the device is within the polygon fence is achieved by utilising the following function, analogous to the one posited by RoundFence.h / .cpp:

```cpp
bool PolyFence::isInLocation(std::pair<double, double> &latLng)
{

    bool oddNodes = false;
    bool current = coordinates.back().second > latLng.second;
    bool previous;

    // Determines whether or not latitude and longitude are within the fence.
    for (int i = 0; i < coordinates.size(); ++i) {
        previous = current;
        current = coordinates[i].second > latLng.second;
        if (current != previous) {
            oddNodes ^= latLng.second * multiples[i] + constants[i] < latLng.first;
        }
    }

    return oddNodes;
```
Functionally, the algorithm compares each side of the polygon against the longitude of the device location. Additionally, a list of nodes are compiled, where each of the nodes represent a point where one side crosses the longitude threshold of the device location. Thus,

* If there are an odd number of points (on each side of the location), then device is said to be within the polygon.

* If, however, there are an even number of nodes, the device location is outside of the polygon.

**Reference:** [Determining Whether A Point Is Inside A Complex Polygon](http://alienryderflex.com/polygon/?fbclid=IwAR1iLUkzQZnRRCWvPyUjvrYXU6W259FduDmq8NhDPSHMaUAtOmUnE_HEoAA)

## Displaying Virtual Fences
_The following image depicts the defined virtual fences. It should be noted that due to time constraints, the web API backend was not implemented. Thus, the project falls just short of being completed due to the backend missing link for the website [frontend is present and is depicted by the following image]._
![Defined virtual fences](https://github.com/itsBelinda/ENG5220-2020-Team13/blob/master/doc/media/Fences.png)