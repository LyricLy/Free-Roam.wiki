ticks are every 20th of a second

one unit is a real-world meter

u = units  
t = tick

the world is grid-based, so decimal units do not exist  
for movement, there is an invisible accumulator  
movement only occurs when the accumulator is 1, and then it resets again to 0

walking speed is 0.07

pickup distance is 1u

players have saturation and hydration attributes, both of which max and start at 100  
s = saturation
h = hydration

players have short-term and long-term stamina attributes. long-term maxes at 100, short-term maxes at long-term  
ss = short-term stamina  
ls = long-term stamina

running uses 1ss/u  
jogging uses 0.2ss/u  
walking uses 0.05ls/u  
sneaking uses 0.01ls/u

short-term stamina regains over time at a rate of ls/3000ss/t at the expense of 0.00625ls/t (only while short-term stamina is not being consumed by an action)  
long-term stamina regains over time at a rate of 0.00035ls/t at the expense of 0.0015625s/t (only while long-term stamina is not being consumed by an action and short-term stamina is at max)

while sleeping, short-term stamina regains instantly with no long-term stamina expense, and long-term stamina regains at 0.0007ls/t