# Taskflow

    javac -d out src/*.java
    java -cp out Main data/example1.csv        # add "naive" for the other algorithm
    java -cp out Main data/cycle.csv
    java -cp out Main data/exercise.csv
    java -cp out Benchmark                     # writes results.csv, by_tasks.svg, by_edges.svg

Input format, one task per line: `id,name,duration,dep1;dep2`

Benchmark graphs have 200 layers (fewer for small sizes). A very deep chain makes the
naive version O(V*V), so discuss that case in your report.
