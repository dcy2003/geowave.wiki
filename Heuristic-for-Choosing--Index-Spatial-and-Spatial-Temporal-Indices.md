This page discussions heuristics for choosing indices. Along with discussions focused on secondary indexing, this discussion will result in solutions integrated into a cost based optimizer.   

The first requirement is determining a low-cost (computative resource) solution for choosing between a spatial index and a spatial temporal index without using statistics.    Each index has an assigned set of dimensions: latitude, longitude and time.  Within a bin, time is bounded. For example, a default bin is one year. The time bounds depend on the index strategy configuration.

Ideally, an an effective index strategy reduces the size and number of ranges of cells (cubes) to search, indexed along the Hilbert space filling curve. A query with a temporal constraint may represent an elongated hyper-rectangle, resulting an many small ranges along of the Hilbert curve.  In this case, a spatial index combined with distributed filtering is an optimal.  In this scenario, time is the least constraining dimension.

In general, the idea is to make a judgement by comparing the least constraining dimensions.
The number of cells per each integral value for a specific dimension i (i is in {latitude, longitude, time}) is 2^bits/(SFCmax(i) - SFCmin(i))
The number of 
For example, along the longitudinal axis, at 20 bits of precision and a range of 360 degrees, the number of cells per degree is roughly 2913.  Multiplied by the query range yields the number of cells to be scanned by the query scanner.  For example, a query over a range 46-48 degrees 2913*2 requires a search of 5826 cells.

The maximum of the total possible cells for each dimension yields the least constraining dimension.   Call this value Tmax.
Using algebra, we see that a QueryRange for a each dimension, QR(i), is:
QR(i) = TCmax * (SFCmax(i) - SFCmin(i)) / 2^bits

Taking the product of all QR(i)


An aside: Consider that, in computation of the Hilbert curve, bits across each dimension are interleaved.  Thus, the least constraining dimension occupies the most significant bit.  A set of interleaved bits, one per dimension can be viewed as a bisecting hyperplane.  The goal can then be restated as minimizing the number of bisecting hyperplanes.  



