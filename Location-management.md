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
As stated, the round fence represents the 