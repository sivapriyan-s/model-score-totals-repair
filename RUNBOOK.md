# Score utility
Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression_check.py (complete expected-value skeleton first)
Problem : The total accumulator must start with zero for each student.
Cause : The variable declared outside of the loop.
Fix : Moved existing total = 0 into outerloop before innerloop.
Command : python app.py and python regression_check.py to run the code and verify the output and errors.
Testing limit : Not tested the negative numbers and not-integers. 
