# INVERSE-OF-A-MATRIX
## Aim:
To write a python program to find the inverse of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner

## **Algorithm:**

**Step 1:** Start the program.

**Step 2:** Import the NumPy library using `import numpy as np`.

**Step 3:** Get the elements of the matrix as input from the user.

**Step 4:** Using the `np.linalg.inv()` function, we can find the inverse of the given matrix.

**Step 5:** Display the inverse of the matrix.

**Step 6:** Stop the program.

## Program:
```
#Program to find the inverse of a matrix.
#Developed by: Abinaya P
#RegisterNumber:212225230003



import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array([[6,2,3],[3,1,1],[10,3,4]])
b=np.linalg.inv(a)
print(b)
```
## Output:
<img width="1191" height="802" alt="Screenshot 2026-11-21 102758" src="https://github.com/user-attachments/assets/c613333d-a9e2-466d-8a41-f44c181904b9" />

## Result:
Thus the inverse of given matrix is successfully solved using python program

