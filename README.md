# Intel 8085 Assembly Language Assignment

## Student Information

- **Name:** omar mahmoud youssef
- **Student ID:** 2025003652
- **Section/Group:** 6

## Assignment Details

**Architecture:** Intel 8085  
**Simulator:** GNUSim8085

## Assignment Questions

### Q1 – 8-Bit Addition with Carry
**File:** `q1_add_carry.asm`

- Reads two 8-bit unsigned numbers from memory addresses `2500H` and `2501H`.
- Adds the two numbers.
- Stores the 8-bit sum at `2502H`.
- Stores the carry flag result at `2503H` (`00H` or `01H`).

### Q2 – 1's and 2's Complement
**File:** `q2_complement.asm`

- Reads an 8-bit number from memory address `2500H`.
- Calculates its 1's complement and stores it at `2501H`.
- Calculates its 2's complement and stores it at `2502H`.

### Q3 – Count Even and Odd Numbers
**File:** `q3_even_odd.asm`

- Reads the array length from memory address `2500H`.
- Reads the array starting at memory address `2501H`.
- Counts even and odd numbers.
- Stores the even count at `2600H`.
- Stores the odd count at `2601H`.

## Repository Files

```text
8085-assignment-StudentID/
│
├── README.md
├── q1_add_carry.asm
├── q2_complement.asm
└── q3_even_odd.asm
```

## Testing

All programs are designed to be tested using GNUSim8085 with the test cases provided in the assignment handout.

## Tools Used

- Intel 8085 Assembly Language
- GNUSim8085
- GitHub
