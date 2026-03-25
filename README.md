# -Midterm-Activity-
my_list = []

for num in range(1, 10):
    if num not in my_list:
        my_list.append(num)

print(len(my_list))

y = 1

for x in range(len(my_list)):
    if x < len(my_list):
        if my_list[x] == y:
            y = y + 1
        else:
            del my_list[x]
            break
    else:
        break

print("The list with unique elements only.")
print(my_list)
