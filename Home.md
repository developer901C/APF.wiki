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