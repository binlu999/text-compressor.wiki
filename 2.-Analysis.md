
> Compressing a file is basically reduce the redundancies in the source file and/or  encoding information using fewer bits than the original representation.

> For the given exercise, the input file can be gigabytes size. Thus, loading the input file to create code dictionary is not possible.

> By analyzing the given test data, we found that
1. repeated data presents in every consecutive lines. We can reduce the repeated data to reduce the file size.
1. there are two long fields which is time at which event occurred, in microseconds-after-midnight and reptime at which the event was reported, in microseconds-after-midnight. We can use the time elapsed after time value to represent reptime. This way results reduction of size.
1. Stream in process line by line and stream out each processed line makes the program can process big file in gigabytes.
