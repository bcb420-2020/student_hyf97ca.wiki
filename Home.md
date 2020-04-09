# My Info


Name: Yi Fei Huang

Github: hyf97ca

[Link to repo](https://github.com/bcb420-2020/hyf97ca)


4th year (+PEY) Bioinformatics and Computational Biology Specialist, Computer Science Major


# Journal Entries

[Journal 1: Initial setup](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-1:-Initial-Setup)

[Journal 2: Docker bad](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-2:-Set-up-Docker-anyways-even-if-will-never-use)

[Journal 3: Cramming general course prep before practice test](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-3:-Rushing-general-course-prep)

[Journal 4: Assignment 1 first steps](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-4:-Start-Assignment-1-finally)

[Journal 5: Data processing part of Assignment 1](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-5:-Actually-processing-the-data)

['Journal 6': Annotation data set: GENCODE](https://github.com/bcb420-2020/student_hyf97ca/wiki/GENCODE)

['Journal 7': A2 start](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-7:-Assignment-2-start)

['Journal 8': A2 analysis](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-8:-Assignment-2:-Analysis)

['Journal 9': GSEA homework](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-9:-GSEA)

['Journal 10': A3](https://github.com/bcb420-2020/student_hyf97ca/wiki/Journal-10:-Assignment-3-Prep)

# Insights

* Docker was as slow as I thought it was going to be running in a quad-core VM Windows host on the latest and greatest PC hardware. Too bad I'm not going to be virtualizing Windows any time soon...

Nerdy explanation:
```
I am inefficiently running Windows as host operating system when I could've switched to Linux which has a much better scheduler and hence more efficient use of my almost server-grade CPU.
For the low low price (~$600, + time and opportunity cost of throwing away perfectly good existing equipment)
of replacing my computer case, motherboard, and power supply (my current parts cost me ~$200, I need to replace motherboard with one with more PCI-E slots,
I need to run two GPUs since my processor does not have integrated graphics so I can passthrough one of them,
my current power supply is inadequate for its current peak load so two GPUs would kill it for sure),
I could even set up a proper dedicated server and a Windows virtual machine (with aforementioned GPU passthrough so I can run programs that need graphics!)
for all of my day-day needs (I need windows for day-day use and gaming, even if Linux claims to have replaced that)!
```

* I wasted a lot of time trying to get the docker image working when I could've just looked up the packages it installed and just used my existing RStudio installation.
