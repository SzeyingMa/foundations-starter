# CSC110 Homework: Reading Log Analyzer
"""
This program analyzes a list of pages read during different study sessions.
It calculates the total, average, number of sessions meeting a goal,
and the largest reading session.
Assume that pages_read contains at least one non negative integer.
"""


def total_pages(pages_read):
    """Return the total number of pages read."""
    total = 0

    # Add the pages from each session to the total.
    for pages in pages_read:
        total += pages

    return total


def average_pages(pages_read):
    """Return the average pages read per session."""
    total = total_pages(pages_read)

    # Divide the total pages by the number of sessions.
    average = total / len(pages_read)

    return average


def count_goal_sessions(pages_read, goal):
    """Count sessions that meet or exceed the reading goal."""
    count = 0

    # Check each session to see whether it meets the goal.
    for pages in pages_read:
        if pages >= goal:
            count += 1

    return count


def largest_session(pages_read):
    """Return the largest number of pages in one session."""
    largest = pages_read[0]

    # Compare each session with the current largest value.
    for pages in pages_read:
        if pages > largest:
            largest = pages

    return largest


if __name__ == "__main__":
    sample_log = [12, 20, 8, 15, 25]
    reading_goal = 15

    print("Reading Log:", sample_log)
    print("Total Pages:", total_pages(sample_log))
    print("Average Pages:", average_pages(sample_log))
    print("Sessions Meeting Goal:",
          count_goal_sessions(sample_log, reading_goal))
    print("Largest Session:", largest_session(sample_log))
```
