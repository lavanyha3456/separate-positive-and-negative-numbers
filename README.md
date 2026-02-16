# separate-positive-and-negative-numbers

NumList = []
Positive = []
Negative = []

Number = int(input("Please enter the Total Number of List Elements : "))
for i in range(1, Number + 1):
    value = int(input("Please enter the Value of %d Element : " %i))
    NumList.append(value)

for j in range(Number):
    if(NumList[j] >= 0):
        Positive.append(NumList[j])
    else:
        Negative.append(NumList[j])

print("Element in Positive List is : ", Positive)
print("Element in Negative List is : ", Negative)


output:
Please enter the Total Number of List Elements : 6
Please enter the Value of 1 Element : 2
Please enter the Value of 2 Element : 3
Please enter the Value of 3 Element : 4
Please enter the Value of 4 Element : 5
Please enter the Value of 5 Element : 6
Please enter the Value of 6 Element : 6
Element in Positive List is :  [2, 3, 4, 5, 6, 6]
Element in Negative List is :  []


