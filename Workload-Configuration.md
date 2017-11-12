## Workload Types

### Filter
Input: 1 stream
Output: 1 stream
Parameters:
 - `distribution`: any class implementing [`org.apache.commons.math4.distribution.IntegerDistribution`](http://commons.apache.org/proper/commons-math/apidocs/org/apache/commons/math4/distribution/IntegerDistribution.html)
 - `distributionParams`: list of params from the implementing class
 - `x`: will drop messages with probability P(X <= x)

### Split
Input: 1 stream
Output: n streams
Parameters:
 - `n`: number of output

## Configuration 

    {
    }