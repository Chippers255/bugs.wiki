Bugs will have many different qualities that can make them unique or act differently, this should hopefully cause different convergences of evolution. The following is a list of all bug qualities.

- [Health](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-health)
- [Hunger](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-hunger)
- [Size]
- [Age]
- [Color]
- [Gender]
- [Offspring]
- [Sanity]

## Bug Health
All bugs will have a health value and will be created with full health. There are a number of defining factors that will affect how a bugs health value changes. If a bug reaches zero health it dies and becomes a red food source.

- Bugs are born with 100% health.
- Lose small amounts of health if they have an empty hunger value.
- Lose large amounts of health if they are attacked.
- Gain small amounts of health if they are not moving and have a sufficient hunger value.

### Estimated Health Values
- Bugs have a maximum of 100 health points.
- Bugs lose 5 health every energy tick they are hungry.
- Bugs lose (20 * Size) health from attacking bugs.
- Bugs gain 5 health every energy tick when not moving and have at least 90% of their hunger.

### Actual Health Values
- N/A as of 2015-01-08

## Bug Hunger
All bugs will have a hunger value and will be created with full hunger. There are a number of different factors that will affect how a bugs hunger value changes. If a bug reaches zero hunger then they will begin losing health.

- Bugs are born with 100% hunger.
- Bugs will lose hunger when walking.
- Bugs will lose more hunger when running.
- Bugs will lose less hunger when no moving.
- Hunger is restored when a bug eats food.
- Two kinds of food red and green.

### Estimated Hunger Values
- Bugs will start with 100 hunger points.
- Bugs will lose 1 hunger point per time tick when walking.
- Bugs will lose 2 hunger points per time tick when running.
- Bugs will lose 0.5 hunger points per time tick when not moving.
- Bugs will gain 100 hunger eating correct food and 50 hunger when eating wrong food.
