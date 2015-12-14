This page discussions heuristics for choosing indices. Along with discussions focused on secondary indexing, this discussion will result in solutions integrated into a cost based optimizer.   


WIP WIP WIPW IPW

The first requirement is determining a low-cost (computative resource) solution for choosing between a spatial index and a spatial temporal index without using statistics.    Each index has an assigned set of dimensions: latitude, longitude and time.  Within a bin, time is bounded. For example, a default bin is one year. The time bounds depend on the index strategy configuration.

# Heuristic without Statistics
Ideally, an an effective index strategy reduces the size and number of ranges of cells (cubes) to search, indexed along the Hilbert space filling curve. A query with a temporal constraint may represent an elongated hyper-rectangle, resulting an many small ranges along of the Hilbert curve.  In this case, a spatial index combined with distributed filtering is an optimal.  In this scenario, time is the least constraining dimension.

In general, the idea is to make a judgement by comparing the least constraining dimensions.

The number of cells per each integral value for a specific dimension d of index i (d is in {latitude, longitude, time}) is 2^bits(d,i)/(SFCmax(d) - SFCmin(d)).

For example, along the longitudinal axis, at 20 bits of precision and a range of 360 degrees, the number of cells per degree is roughly 2913.  Multiplied by the query range yields the number of cells to be scanned by the query scanner.  For example, a query over a range 46-48 degrees 2913*2 requires a search of 5826 cells.

    CELLS(d,i) = QR(d,i)/(SFCmax(d) - SFCmin(d)) * 2^bits(d,i)

The maximum of the total possible cells for each dimension yields the least constraining dimension for a query and a given index.   
Call this value TCmax(i).  One method of comparing an index's constraints for a given query is to compare the query areas. Since the area of each cell may different based on the precision for dimension in each index.  

Ideally, we want to measure area.  First compute Max bits per dimension d over all indices.

   MB(d) = max(2^{bits(d,i) for all i})
   CR(d,i) = MB(d)/2^bits(d,i)
   CELL_AREA = product{CS(d) over all d}

Next is to adjusted the CELLS into the appropriate size.

   ACELLS(d,i) = CELLS(d,i)*CR(d,i) 
               = QR(d,i) * 2^bits(d,i)/(SFCmax(d) - SFCmin(d)) * MB(d)/2^bits(d,i)
               = QR(d,i) / (SFCmax(d) - SFCmin(d)) * MB(d) 
Comparing the query area requires normalizing the cell widths or normalized query ranges. 

The adjusted query region per dimension is computed as follows:

    AQR(d,i) = TCmax(i) * (SFCmax(d) - SFCmin(d)) / 2^bits(d, i).

Rather than use this approach, we first look at how each dimension is represented in the Hilbert curve. In computation of the Hilbert curve, bits across each dimension are interleaved.  Thus, the least constraining dimension occupies the most significant bit.  Each bit splits the search space.  Ideally, we want the search space split at the right most bit.  Thus, we want to maximum the determining bit **from** the left.

The next step is determine the number of bits from the left.  First, lets determine a ratio of the number of bits used per dimension

      log( CELLS(d,i) ) is the number of bits used to represent a cell number.
      MB(d) = log( CELLS(d,i) ) / bits(d,i)
            = log(QR(d,i) * 2^bits(d,i)/(SFCmax(d) - SFCmin(d)))/bits(d,i)
            = (bits(d,i) - log((SFCmax(d) - SFCmin(d))/QR(d,i))) / bits(d,i)

The maximum of the is TRmax.  TB = sum of bits(d) for all d.
The bits from the left for an index is(1-TRMax) * TB.  Maximizing the bits from the left is choosing the index with smallest precision.



Using the adjusted dimension, recompute (conflation) the search cells.  Applying some algebra, the adjusted cell amount is TCMax(i). 

    ACELLS(d,i) = AQR(d,i) * 2^bits(d,i)/(SFCmax(d) - SFCmin(d))
              = TCmax(i) * (SFCmax(d) - SFCmin(i)) / 2^bits(d,i)  * 2^bits(d,i)/(SFCmax(d) - SFCmin(d))
              = TCmax(i)

The end goal


 
# Statistics Approach

Determine the most constraining dimension using a histogram. First determine the number of items that fall within the adjusted query range (from above AQR(d,i)) per dimension.  Choose the index i which contains the smallest most value.  

# Brute Force Approach with Statistics

Compute the query ranges for each index.  Then intersect with the histograms over row ranges for index.  Choose the set of ranges for the smallest range set.



