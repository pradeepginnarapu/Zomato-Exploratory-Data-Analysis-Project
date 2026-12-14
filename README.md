# Zomato-Exploratory-Data-Analysis-Project
Project Overview
This project explores a Zomato restaurant dataset using Python. It
examines restaurant types, customer votes, ratings, approximate cost for
two people, table-booking availability, and online-order availability.
Objectives
- Explore customer votes and ratings across restaurant types.
- Identify restaurants with the highest number of votes.
- Compare average ratings and costs by restaurant type.
- Examine table-booking and online-order availability.
- Visualize patterns and relationships in the dataset.
Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
Dataset
The notebook loads zomato_data[1].csv.
- Records: 148 restaurants
- Columns: 7
- Fields: Restaurant Name, Online_Order, Book_Table, Rate, Votes,
  Approx_Cost (For Two People), and Listed_In (Type)
Data Cleaning & Preparation
- Converted Rate from text in x/5 format to a numeric value.
- Converted column names to lowercase.
- Renamed approx_cost(for two people) to approx_cost.
- Checked missing values and duplicate rows; the notebook reported
  no missing values and no duplicate rows.
EDA Questions
1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer
   votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type has the highest number of restaurants?
7. What ratings do restaurants commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Which order mode---online or offline---gets better ratings?
10. Which restaurant types have more offline-ordering records?
Key Findings
- Votes by restaurant type: Dining received 20,363 votes, followed
  by other (9,367), Cafes (6,434), and Buffet (3,028).
- Table booking: 8 restaurants offer table booking; 140 do not.
- Most-voted restaurants: Empire Restaurant (4,884), Meghana Foods
  (4,401), Onesta (2,556), Onesta (2,556), and Kabab Magic (1,720).
- Average ratings: Other (3.91), Buffet (3.84), Cafes (3.77), and
  Dining (3.57).
- Average cost for two: Buffet (671.43), other (668.75), Cafes
  (545.65), and Dining (357.27).
- Restaurant-type counts: Dining has the largest number of records
  (110), followed by Cafes (23), Buffet (7), and other (8).
- Online-order availability by type: Dining has 77 records without
  online ordering and 33 with online ordering. Cafes has 8 without and
  15 with; Buffet has 3 without and 4 with; other has 2 without and 6
  with.
- The notebook also visualizes rating distribution, ratings against
  votes, and ratings by online-order mode.
Conclusion
The analysis shows that Dining accounts for the largest share of
restaurant records and customer votes in this dataset. Buffet has the
highest average cost for two people, while the other category has the
highest average rating. Table booking is available at only a small
number of the listed restaurants. The notebook uses charts and grouped
summaries to explore these patterns.
