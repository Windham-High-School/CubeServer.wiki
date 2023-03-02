# Explanation of scoring methods, effective v1.0.0

Every datapoint submitted by a team has a rawscore attribute. Some types of data cannot be worth more than 0 points.

The rawscore is determined statically and stored in the database when the datapoint is scored upon its submission, and re-evaluated by manual intervention of the admin.
The actual score contribution is determined dynamically by multiplying the rawscore with the team's multiplier.

The team's score is a static attribute as well. This may only be re-evaluated in full by the admin's intervention. Typically, a team's score is only incremented by the evaluation of a datapoint's score contribution. Team scores may be incremented or decremented by the admin. If their score is completely force-re-evaluated by admin intervention, this will erase any increment modifications performed manually by the admin.

A prospective feature to allow admin's manual score increments or decrements to create an actual datapoint in the database is tracked by [Issue #145](https://github.com/Windham-High-School/CubeServer/issues/145).