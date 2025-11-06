# menu1
number_list =[]
name_list =[]

while True :
    print("1)add number list:")
    print("2)show list sort number from big to small:")
    print("3)add name capital letters:")
    print("4)remove name:")
    print("5)exit:")
    option = input("enter your option:")

    if option == "1" :
        number = int(input("enter your number:"))
        number_list.append(number)



    elif option == "2" :
        print("your list:",number_list)
        number_list.sort(reverse=True)
        print(number_list)


    elif option == "3" :
        name = input("enter your name:").upper()
        name_list.append(name)
        print("your list:",name_list)

    elif option == "4" :
         remove_name = input("enter your name want to remove:").upper()
         name_list.remove(remove_name)
         print(name_list)

    elif option == "5" :
        print("exit")
        break
