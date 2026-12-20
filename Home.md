# [PLOT-01] Bar chart: Mobile games ratings
import matplotlib.pyplot as plt

games = ["Pubg", "FreeFire", "MineCraft", "GTA-V", "Call of duty", "FIFA 22"]
rating = [4.5, 4.8, 4.7, 4.6, 4.1, 4.3]
colors = ["black", "red", "green", "blue", "yellow", "black"]

plt.bar(games, rating, color=colors, label="Rating")
plt.title("Games Rating 2022")
plt.xlabel("Games")
plt.ylabel("Rating")
plt.legend()
plt.show()

# [PLOT-02] Horizontal bar chart: Runs scored
from matplotlib import pyplot as plt

players = ["Virat", "Rohit", "Shikhar", "Hardik"]
runs = [51, 87, 45, 67]

plt.barh(players, runs, color="green")
plt.title("Score Card")
plt.xlabel("Players")
plt.ylabel("Runs")
plt.show()

# [PLOT-03] Bar chart: Class strength
import matplotlib.pyplot as plt

classes = ["VII", "VIII", "IX", "X"]
students = [40, 45, 35, 44]
colors = ["red", "green", "blue", "orange"]

plt.bar(classes, students, color=colors)
plt.title("Class Strength")
plt.xlabel("Class")
plt.ylabel("Students")
plt.show()

# [PLOT-04] Pie chart: Programming language popularity
import matplotlib.pyplot as plt

languages = ["Java", "Python", "PHP", "JavaScript", "C#", "C++"]
popularity = [10, 20, 17, 23, 20, 10]
colors = ["Red", "Purple", "Orange", "Yellow", "Green", "Blue"]
explode = (0.1, 0, 0, 0, 0, 0)

plt.pie(
    popularity,
    explode=explode,
    labels=languages,
    colors=colors,
    autopct="%1.1f%%",
    shadow=True,
    startangle=140,
)
plt.axis("equal")
plt.show()

# [PLOT-05] Pie chart: Desserts distribution
import matplotlib.pyplot as plt

labels = ["Cookies", "Jellybean", "Milkshake", "Cheesecake"]
sizes = [38.4, 40.6, 20.7, 10.3]
colors = ["yellowgreen", "gold", "lightskyblue", "lightcoral"]

patches, texts = plt.pie(sizes, colors=colors, shadow=True, startangle=90)
plt.legend(patches, labels, loc="best")
plt.axis("equal")
plt.tight_layout()
plt.show()

# [PLOT-06] Pie chart: Cars dataset
import matplotlib.pyplot as plt

cars = ["AUDI", "BMW", "FORD", "TESLA", "JAGUAR", "MERCEDES"]
data = [23, 17, 35, 29, 12, 41]

plt.figure(figsize=(10, 7))
plt.pie(data, labels=cars)
plt.show()

# [PLOT-07] Line plot: Monthly sales report
import matplotlib.pyplot as pp

mon = ["January", "February", "March", "April", "May", "June"]
sales = [2500, 2100, 1700, 3500, 3000, 3800]

pp.plot(
    mon,
    sales,
    label="Sales",
    color="r",
    linestyle="dashed",
    linewidth=4,
    marker="o",
    markerfacecolor="k",
    markeredgecolor="b",
)
pp.title("Sales Report")
pp.xlabel("Months")
pp.ylabel("Sales")
pp.legend()
pp.show()

# [PLOT-08] Multi-line graph: Match summary
import matplotlib.pyplot as mpp

o = [5, 10, 15, 20]
r_india = [30, 80, 120, 200]
r_aust = [25, 85, 100, 186]

mpp.plot(o, r_india, "Red", label="India")
mpp.plot(o, r_aust, "Yellow", label="Australia")
mpp.xlabel("Overs")
mpp.ylabel("Runs")
mpp.title("Match Summary")
mpp.legend()
mpp.show()

# [PLOT-09A] Multi-line graph: Pakistan vs. India population
import matplotlib.pyplot as plt

year = [1960, 1970, 1980, 1990, 2000, 2010]
pop_pakistan = [44.91, 58.09, 78.07, 107.7, 138.5, 170.6]
pop_india = [449.48, 553.57, 696.783, 870.133, 1000.4, 1309.1]

plt.plot(year, pop_pakistan, color="g", label="Pakistan")
plt.plot(year, pop_india, color="orange", label="India")
plt.xlabel("Year")
plt.ylabel("Population in million")
plt.title("Pakistan India Population till 2010")
plt.legend()
plt.show()

# [PLOT-09B] Multi-line graph: Clothes store sales report
import matplotlib.pyplot as plt

Month = ["March", "April", "May", "June", "July", "August"]
Jeans = [1500, 3500, 6500, 6700, 6000, 6800]
T_Shirts = [4400, 4500, 5500, 6000, 5600, 6300]
Shirts = [6500, 5000, 5800, 6300, 6200, 4500]

plt.plot(Month, Jeans, color="g", label="Jeans")
plt.plot(Month, T_Shirts, color="b", label="T-Shirts")
plt.plot(Month, Shirts, color="r", label="Shirts")
plt.xlabel("Month")
plt.ylabel("Commodity")
plt.title("Sales Report")
plt.legend()
plt.show()

# [PLOT-10] Customized line chart: Sales stats
import matplotlib.pyplot as plt

Month = ["January", "February", "March", "April", "May", "June"]
Sales = [2500, 2100, 1700, 3500, 3000, 3800]

plt.plot(
    Month,
    Sales,
    color="r",
    linewidth=5,
    linestyle="dashed",
    marker="o",
    markeredgecolor="blue",
    label="Sales",
)
plt.xlabel("Month")
plt.ylabel("Sales")
plt.title("Sales Stats")
plt.legend()
plt.show()

# [PLOT-11] Line chart with grid: Temperature analysis
import matplotlib.pyplot as plt

date = ["25/12", "26/12", "27/12"]
temp = [8.5, 10.5, 6.8]

plt.plot(date, temp)
plt.xlabel("Date")
plt.ylabel("Temperature")
plt.title("Date wise Temperature")
plt.grid(True)
plt.yticks(temp)
plt.show()

# [CV-01] Load image and set title
import cv2
import matplotlib.pyplot as plt
import numpy as np

img = cv2.imread("octopus.png")
plt.imshow(img)
plt.title("Octopus")
plt.axis("off")
plt.show()

# [CV-02] Convert BGR to RGB and grayscale
import cv2
import matplotlib.pyplot as plt
import numpy as np

img = cv2.imread("octopus.png")
rgb_img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

plt.imshow(rgb_img)
plt.title("Octopus")
plt.axis("off")
plt.show()

# Grayscale version
gray_img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# [CV-03] Print grayscale image shape
import cv2

img = cv2.imread("octopus.png", 0)
print(img.shape)

# [CV-04] Display min and max pixel values
import cv2

img = cv2.imread("octopus.png", 0)
print(img.min())
print(img.max())

# [CV-05] Crop/extract ROI
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("octopus.png")
roi = img[150:400, 100:200]

plt.imshow(cv2.cvtColor(roi, cv2.COLOR_BGR2RGB))
plt.title("Octopus")
plt.axis("off")
plt.show()

# [CV-06] Save image
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("octopus.png")
cv2.imwrite("oct.jpg", img)

plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Octopus")
plt.axis("off")
plt.show()
