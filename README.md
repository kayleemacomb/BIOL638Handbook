# Python Basics

Python is useful in bioinformatics for processing data, performing calculations, and automating tasks.

## Variables and Data Types

Variables store values such as integers, floats, and strings.

```python
number = 10
decimal = 2.5
sequence = "ATGC"

print(sequence)
```

Strings are useful for handling DNA/RNA sequences.

```python
seq = "atgcgtaacg"

seq = seq.upper()            # make uppercase
print(len(seq))              # sequence length
print(seq.count("G"))        # count a base
print(seq[0:3])              # first codon (slicing)
print(seq[::-1])             # reverse the sequence
```

## User Input

The input() function allows users to enter information.

```python
number = float(input("Enter a number: "))
print(number)
```

## If and Else Statements

Conditional statements allow a program to make decisions.

```python
x = 5

if x > 2:
    print("Greater than 2")
else:
    print("Not greater than 2")
```

## Loops

A for loop repeats an operation.

```python
for number in range(5):
    print(number)
```

A while loop continues while a condition is true.

```python
n = 5

while n > 0:
    print(n)
    n = n - 1
```

## Lists

Lists store multiple values. Indexing starts at 0.

```python
numbers = [10, 20, 30]
numbers.append(40)
print(numbers[0])
```

## Functions and Modules

Functions allow code to be reused. Modules provide additional functions.

```python
import math

def square_root(number):
    return math.sqrt(number)

print(square_root(25))
```

## Reading Files

Files can be opened and read one line at a time. The split() method separates values in tab-delimited files.

```python
with open("data_file.txt", "r") as infile:
    for line in infile:
        values = line.split("\t")
        print(values[0])
```

## Error Handling

Try and except can be used to handle invalid input.

```python
try:
    number = float(input("Enter a number: "))
except ValueError:
    print("Invalid input")
```

## Basic Statistics

Python can be used to calculate descriptive statistics.

```python
numbers = [10, 20, 30, 40]

average = sum(numbers) / len(numbers)

print("Average:", average)
print("Maximum:", max(numbers))
print("Minimum:", min(numbers))
```

## Helpful Tips

- Remember that indexing starts at 0.
- Use proper indentation.
- Import modules at the beginning of scripts.
- Check user input before performing calculations.
- Test scripts with different inputs.
- Read error messages from the bottom up, the last line usually says what went wrong.

## Converting DNA to RNA

The replace() method can be used to convert a DNA coding strand into an RNA sequence by replacing thymine with uracil.

```python
dna = "ATGCGT"
rna = dna.replace("T", "U")

print(rna)
```

The output is AUGCGU. Make sure the DNA sequence is uppercase before using replace().

## Finding the Reverse Complement

The reverse complement of a DNA sequence can be found using the translate() function and string slicing.

```python
sequence = "ATGCGT"
complement = sequence.translate(str.maketrans("ATGC", "TACG"))
reverse_complement = complement[::-1]

print(reverse_complement)
```

The output is ACGCAT. This works by replacing each nucleotide with its complementary base and then reversing the sequence.

## Calculating GC Content

GC content is the percentage of guanine and cytosine in a DNA sequence.

```python
sequence = "ATGCGTACG"
gc = sequence.count("G") + sequence.count("C")
gc_content = (gc / len(sequence)) * 100

print(gc_content)
```

The count() function counts each base and len() gives the total length of the sequence. Make sure the sequence is uppercase and not empty before calculating.
