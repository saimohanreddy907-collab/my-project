import turtle

# Create screen
screen = turtle.Screen()
screen.title("Simple Logo")

# Create turtle
pen = turtle.Turtle()
pen.speed(5)
pen.pensize(3)

# Draw circle
pen.color("blue")
pen.begin_fill()
pen.circle(80)
pen.end_fill()

# Write letter
pen.penup()
pen.goto(-20, -30)
pen.color("white")
pen.write("K", font=("Arial", 50, "bold"))

# Hide turtle
pen.hideturtle()

# Keep window open
turtle.done()
