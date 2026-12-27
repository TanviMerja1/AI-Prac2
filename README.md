# AI-Prac2
Variables, Data Types, Operators, Loop &amp; Iterations in Python
print("Variables, Data Types, Operators, Loop & Iterations")
print("---------------------")

print("Variables")
print("---------------------")

name = "Tanvi"
age = 20
marks = 85.5
is_pass = True

print("Name: ",name)
print("Age: ",age)
print("Marks: ",marks)
print("Pass: ",is_pass)

print("---------------------")
print("Data-type")
print("---------------------")

print("Tanvi",type(name))
print("20",type(age))
print("80.5",type(marks))
print("Pass",type(is_pass))

print("---------------------")
print("Arithmatic operators")
print("---------------------")

num1=10
num2=2

print("Addition ",num1+num2)
print("Substraction ",num1-num2)
print("Multiplication ",num1*num2)
print("Division ",num1/num2)
print("Modulus ",num1%num2)
print("Power ",num1**num2)

print("---------------------")
print("Comparison operators")
print("---------------------")

print("10 == 2",num1==num2)
print("10 != 2",num1!=num2)
print("10 < 2",num1<num2)
print("10 > 2",num1>num2)

print("---------------------")
print("Logical operator")
print("---------------------")
print("10 > 2 or 10 < 2",num1>num2 or num1<num2)
print("10 > 2 and 10 < 2",num1>num2 and num1<num2)
print("not 10 > 2",not 10 > 2)

# ------------------------------------
# Assignment Operators
# ------------------------------------
print("------------------------------------")
print("Assignment Operators")
print("------------------------------------")

x = 10
print("Initial Value :", x)

x += 5
print("After += 5 :", x)

x -= 2
print("After -= 2 :", x)

x *= 3
print("After *= 3 :", x)

x /= 2
print("After /= 2 :", x)

# ------------------------------------
# For Loop
# ------------------------------------
print("------------------------------------")
print("For Loop")
print("------------------------------------")

for i in range(1, 6):
    print("Number :", i)

# ------------------------------------
# While Loop
# ------------------------------------
print("------------------------------------")
print("While Loop")
print("------------------------------------")

count = 1

while count <= 5:
    print("Count :", count)
    count += 1

# ------------------------------------
# Nested Loop
# ------------------------------------
print("------------------------------------")
print("Nested Loop")
print("------------------------------------")

for i in range(1, 4):
    for j in range(1, 4):
        print(i, j)

# ------------------------------------
# Break Statement
# ------------------------------------
print("------------------------------------")
print("Break Statement")
print("------------------------------------")

for i in range(1, 11):
    if i == 6:
        break
    print(i)


print("==============================================")
print("Program Completed Successfully")
print("==============================================")

