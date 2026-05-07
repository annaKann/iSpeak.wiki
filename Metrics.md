# Metrics Description: HEART Framework

The HEART framework is a set of metrics designed to measure user experience (UX) and the overall success of a product. It evaluates both qualitative and quantitative aspects of product usage. The framework focuses on five key areas: Happiness, Engagement, Adoption, Retention, and Task Success, and this page serves as an overview for those 5 sections.

## Happiness
Measures user satisfaction and attitude toward the value of the product.

### Key Metrics:
- **Net Promotor Score (NPS):** How likely or users are to recommend the app to other people, measured on a scale of 1-10.

- **Goal Completion Rate:** The user simply completing the goals that they've set out using the program and the number of goals that they complete, collected per user per week.

### Metrics Collection:
- **NPS:** Collected through a survey after users sign in a certain number of times, asking them to rate their likelihood of recommending the app to their friends and family on a scale of 0 to 10. The score is calculated by subtracting the percentage of detractors from the percentage of promoters.

- **Goal Completion Rate:** will be a number stored into a variable in Firebase which the team has access to. We take the number of goals completed, divided by 7 since we calculate it per week.

## Engagement
Measures how frequently users interact with the app.

### Key Metrics:

- **Average session duration:** The amount of time on average that the user spends making a workout.

### Metrics Collection:

- **Average Session Duration:** Session Duration will be actively tracked in Firebase for each user as this metric will be calculated testing periods.

## Adoption
How many new users start using the app.

### Key Metrics:

- **Net Promotor Score (NPS):** How likely or users are to recommend the app to other people, measured on a scale of 1-10.

- **Number of Registered Users:** How many users are registered on the app.

### Metrics Collection:

- **Net Promotor Score (NPS):** Collected through a survey after users sign in a certain number of times, asking them to rate their likelihood of recommending the app to their friends and family on a scale of 0 to 10. The score is calculated by subtracting the percentage of detractors from the percentage of promoters.

- **Number of Registered Users:** Collected in Firebase through looking at the previously created "users" collection.

## Retention
How many users keep coming back to the app over time 

### Key Metrics: 

- **Average Streak:** How many times users log a workout on average.

- **Time from Last Login:** The time elapsed since a user's last login, helping to track user engagement frequency.

### Metrics Collection:

- **Average Streak:** Collected through a "total Workouts" field in the goals and users collection in Firebase.

- **Time from Last Login:** Measured through Firebase in the users collection

## Task Success
Measures how well users are able to complete tasks and achieve their goals.

### Key Metrics:

- **Goal completion:** The amount of goals each user have met via completing workouts.

### Metrics Collection:

- **Goal completion:** Collected in Firebase.




