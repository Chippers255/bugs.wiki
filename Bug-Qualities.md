Bugs will have many different qualities that can make them unique or act differently, this should hopefully cause different convergences of evolution. The following is a list of all bug qualities.

- [Health](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-health)
- [Hunger](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-hunger)
- [Size](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-size)
- [Age](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-age)
- [Colour](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-colour)
- [Gender](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-gender)
- [Offspring](https://github.com/Chippers255/bugs/wiki/Bug-Qualities#bug-offspring)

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

### Actual Hunger Values
- N/A as of 2015-01-08

## Bug Size
All bugs have one of three size values. These bug sizes represent large, medium, and small,

- Larger bugs require more energy to move
- Smaller bugs require less energy to move
- Larger bugs can do more damage to smaller bugs when attacking
- smaller bugs do less damage to larger bugs when attacking

### Estimated Size Values
- Bug sizes are 1,2,3
- Energy expenditure is size x movement speed
- Attack strength is bug 1 size divided by bug 2 size multiplied by 20

### Actual Size Values
- N/A as 2015-01-10

## Bug Age
A bugs age is determined by the number of time ticks they are alive. Have not decided on any advantages or repercussions to living longer. This could be used as a measure of fitness for reproduction.

## Bug Colour
A bugs colour will represent what food type a bug a most suited to consume.

- Bugs will gain full hunger if they consume similar coloured food but only half hunger if they consume differently coloured food.

### Estimated Colour Values
- 4 different bug varieties, randomly initiated with 1 of 4 colours

### Actual Colour Values
- N/A as of 2015-01-10

## Bug Gender
A bugs gender will be a deciding factor in procreation. Bugs can only mate with another bug of the opposite gender.

### Estimated Gender Values
- Only two types of genders

### Actual Gender Values
- N/A as of 2015-01-10

## Bug Offspring
This value will indicate the upper and lower bounds of the number of offspring a bug is capable of producing. The lower bound will be the parent with the smallest value and the upper bound will be the parent with the largest value.

### Estimated Offspring Values
- Offspring value can be between 1 and 10

### Actual Offspring Values
- N/A as of 2015-01-10