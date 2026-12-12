# Surf Heap Competition

A Java console application that generates surfing competition matchups from competitors' scores using a max-heap data structure.

## How it works

The project reads competitors and scores from a text file, inserts them into a max heap, displays the heap and generates a round lineup. The intended scheduling approach pairs similarly placed competitors and awards the highest-scoring surfer a bye when the number of competitors is odd. For even counts, the original design pairs the highest-scoring surfer with the lowest-scoring surfer.

The implementation pairs sibling heap nodes and, for even counts, the root with the last heap entry. A max heap does not guarantee that its last entry is the minimum or that sibling scores are the closest possible match. The intended pairing quality and edge cases have not been independently validated.

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [`src/Driver.java`](src/Driver.java) | Application entry point and demonstration |
| [`src/HeapSurf.java`](src/HeapSurf.java) | Heap operations, input, matchups and output |
| [`src/Surfer.java`](src/Surfer.java) | Competitor name and score |
| [`src/surfers.txt`](src/surfers.txt) | Input data file |

## Installation

A Java Development Kit (JDK) is required. The source can be compiled from the repository root with:

```sh
javac src/*.java
```

The original implementation uses a hard-coded Windows input-file location. It is not portable as checked in; the input must be available at the expected location for the program to run. No source or configuration changes were made in this documentation update.

## Usage

Provide one competitor name and integer score per pair, for example:

```text
Surfer1
100
Surfer2
150
Surfer3
125
Surfer4
75
```

Once the input location is satisfied, the entry point is `Driver` (`java -cp src Driver`). The application displays the lineup and writes `Surfers_Round.txt` in its working directory, replacing the existing output file if present.

## Screenshot of Surf Heap Competition

![Surf Heap Competition screenshot](https://gdurl.com/mKeQ)

The original external screenshot reference is retained; its availability was not verified during this review.

## Validation Status

The input, heap operations, pairing logic and output filename were checked against the Java sources. Compilation, runtime behavior, screenshot availability and optimality of the scheduling algorithm were not verified.

## License

See [LICENSE](LICENSE).
