Welcome to the Loan_Calculator wiki!
Formulas:
Annuity payment:
A = P * ((i * (1 + i)^n) / ((1 + i)^n - 1))
Loan principal:
P = A / ((i * (1 + i)^n) / ((1 + i)^n - 1))
The number of payments:
n = log1 + i(A / (A - i * P))
A = annuity payment;
P = loan principal;
i = nominal (monthly) interest rate. Usually, it’s 1/12 of the annual interest rate, and usually, it’s a floating value, not a percentage. For example, if your annual interest rate = 12%, then i = 0.01;
n = number of payments. This is usually the number of months in which repayments will be made.

Differentiated payment:
Dm = P / n + i * (P - ((P * (m - 1)) / n))
Dm = mth differentiated payment;
P = the loan principal;
i = nominal interest rate. This is usually 1/12 of the annual interest rate, and it’s usually a float value, not a percentage. For example, if our annual interest rate = 12%, then i = 0.01.
n = number of payments. This is usually the number of months in which repayments will be made.
m = current repayment month.