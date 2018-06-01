daysOfTheWeek = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
import turtle

myPen = turtle.Turtle()
myPen.speed(0)
myPen.color("#0000000")


# This function draws a box by drawing each side of the square and using the fill function
def box(intDim):
    myPen.begin_fill()
    # 0 deg.
    myPen.forward(intDim)
    myPen.left(90)
    # 90 deg.
    myPen.forward(intDim)
    myPen.left(90)
    # 180 deg.
    myPen.forward(intDim)
    myPen.left(90)
    # 270 deg.
    myPen.forward(intDim)
    myPen.end_fill()
    myPen.setheading(0)
	

boxSize = 10	
#Position myPen in top left area of the screen
myPen.penup()
myPen.forward(-100)
myPen.setheading(90)
myPen.forward(100)
myPen.setheading(0)


##Here is an example of how to draw a box	
#box(boxSize)


##Here are some instructions on how to move "myPen" around before drawing a box.
#myPen.setheading(0) #point to the right, 90 to go up, 180 to go to the left 270 to go down
#myPen.penup()
#myPen.forward(boxSize)
#myPen.pendown()

#Here is how your PixelArt is stored (using a "list of lists")
pallet = ["#4B610B" , "#FAFAFA" , "#DF0101" , "#FE9A2E"]
pixels = [[1,1,1,1,2,2,2,2,2,2,2,2,1,1,1,1]]
pixels.append([1,1,1,2,2,2,2,2,2,2,2,2,2,2,2,1])
pixels.append([1,1,1,0,0,0,3,3,3,3,3,0,3,1,1,1])
pixels.append([1,1,0,3,0,3,3,3,3,3,3,0,3,3,3,1])
pixels.append([1,1,0,3,0,0,3,3,3,3,3,3,0,3,3,3])
pixels.append([1,1,0,0,3,3,3,3,3,3,3,0,0,0,0,1])
pixels.append([1,1,1,1,3,3,3,3,3,3,3,3,3,3,1,1])
pixels.append([1,1,1,0,0,2,0,0,0,0,2,0,1,1,1,1])
pixels.append([1,1,0,0,0,2,0,0,0,0,2,0,0,0,1,1])
pixels.append([0,0,0,0,0,2,2,2,2,2,2,0,0,0,0,0])
pixels.append([3,3,3,0,2,3,2,2,2,2,3,2,0,3,3,3])
pixels.append([3,3,3,3,2,2,2,2,2,2,2,2,3,3,3,3])
pixels.append([3,3,3,2,2,2,2,1,1,2,2,2,2,3,3,3])
pixels.append([1,1,1,2,2,2,1,1,1,1,2,2,2,1,1,1])
pixels.append([1,0,0,0,0,1,1,1,1,1,1,0,0,0,0,1])
pixels.append([0,0,0,0,0,1,1,1,1,1,1,0,0,0,0,0])


for i in range (0,len(pixels)):
    for j in range (0,len(pixels[i])):
		myPen.color(pallet[pixels[i][j]])
		box(boxSize)
		myPen.penup()
		myPen.forward(boxSize)
		myPen.pendown()	
    myPen.setheading(270) 
    myPen.penup()
    myPen.forward(boxSize)
    myPen.setheading(180) 
    myPen.forward(boxSize*len(pixels[i]))
    myPen.setheading(0)
    myPen.pendown()

