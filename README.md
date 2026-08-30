# lab_exercise_week3

# Program 1: Video Rental Calculator

new_releases = int(input("Enter number of new releases: "))
oldies = int(input("Enter number of oldies: "))
nights = int(input("Enter number of nights: "))

new_release_cost = new_releases * 3.00 * nights
oldies_cost = oldies * 2.00 * nights

total_rental_cost = new_release_cost + oldies_cost

print(f"Total rental cost: {total_rental_cost:.2f}")
