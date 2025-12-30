import random

rock = '''
    _______
---'   ____)
      (_____)
      (_____)
      (____)
---.__(___)
'''

paper = '''
    _______
---'   ____)____
          ______)
          _______)
         _______)
---.__________)
'''

scissors = '''
    _______
---'   ____)____
          ______)
       __________)
      (____)
---.__(___)
'''
choice1 = int(input("What do you choose? Type 0 for rock, 1 for Paper and 2 for scissors"))

computer=[0,1,2]
graphic=[paper,rock,scissors]
choice2= random.choice(computer)

if (choice1 == 1 and choice2 == 0):
    print("computer: "+rock )
    print("player: "+paper)
    print("YOU WIN!")
elif (choice1 == 0 and choice2 == 2):
    print("computer: "+scissors)
    print("player: "+rock)
    print("YOU WIN!")
elif choice1== 2 and choice2== 1:
    print("computer: "+paper )
    print("player: "+scissors)
    print("YOU WIN!")
elif choice1==choice2:
    print("computer :"+ graphic[choice2])
    print("player :"+ graphic[choice2])
    print("draw!")

else:
    print("YOU LOSE!")give me read me file for this code
import random

rock = '''
    _______
---'   ____)
      (_____)
      (_____)
      (____)
---.__(___)
'''

paper = '''
    _______
---'   ____)____
          ______)
          _______)
         _______)
---.__________)
'''

scissors = '''
    _______
---'   ____)____
          ______)
       __________)
      (____)
---.__(___)
'''
choice1 = int(input("What do you choose? Type 0 for rock, 1 for Paper and 2 for scissors"))

computer=[0,1,2]
graphic=[paper,rock,scissors]
choice2= random.choice(computer)

if (choice1 == 1 and choice2 == 0):
    print("computer: "+rock )
    print("player: "+paper)
    print("YOU WIN!")
elif (choice1 == 0 and choice2 == 2):
    print("computer: "+scissors)
    print("player: "+rock)
    print("YOU WIN!")
elif choice1== 2 and choice2== 1:
    print("computer: "+paper )
    print("player: "+scissors)
    print("YOU WIN!")
elif choice1==choice2:
    print("computer :"+ graphic[choice2])
    print("player :"+ graphic[choice2])
    print("draw!")

else:
    print("YOU LOSE!")
