# Calculator

num1 = float(input( "first num: "))
operator = input("the operator (+ - * /): ")
num2 = float(input("second num : "))

if operator == '+':
    print(num1 + num2)
elif operator == '-':
    print(num1 - num2)
elif operator == '*':
    print(num1 * num2)
elif operator == '/':
    print(num1 / num2)
else:
    print("invalid ")
