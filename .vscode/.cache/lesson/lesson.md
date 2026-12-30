# Lesson: 37: Random Multiples

Cheat concern: medium

## Estimated time

~35 minutes

## Goal

Write a C# program that makes 20 random numbers and shows which of them are multiples of 5.

## Concepts

Random in a loop, List<int> or int[], foreach, % to test for multiples, and string.Join().

## Instructions (step by step)

Lesson: Random Multiples. The student writes a C# program that makes 20 random numbers and shows which of them are multiples of 5.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Plan the output. The example shows all numbers first and then only the multiples, so the numbers must be kept. Ask where they can be stored. A list or an array are both fine.
3. Make 20 numbers. A loop makes random numbers from 1 to 50 and stores them. The Random is created once, before the loop.
4. Filter. Recap % from assignment 35. A second loop looks at each stored number and keeps the ones that leave nothing over when divided by 5. A second list for the matches makes printing easy.
5. Show both lines. string.Join from assignment 32 puts commas between the numbers.
6. Test it. Have the student compare the two lines by eye. Ask what the program shows when no number matches: this is rare, and an empty line is fine.
7. Explain it. Ask the student, in their own words, why the numbers are stored first, and how % finds the multiples.

Common mistakes: making new random numbers in the second loop so the lines do not match, Next(1, 50) which never gives 50, % 5 without == 0, filtering the wrong list, creating the list inside the loop.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Compare the two lines of output and check that nothing is missing and nothing is extra. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Store 20 random numbers**
   Student must show: A loop makes 20 random numbers from 1 to 50 and stores them.
3. **Show all numbers**
   Student must show: The program shows all 20 stored numbers.
4. **Find the multiples of 5**
   Student must show: The program goes through the same stored numbers and uses % to keep only the multiples of 5.
5. **Compare the two lines**
   Student must show: The student checked by eye that every multiple of 5 from the first line is in the second, and nothing else.
6. **Explain it**
   Student must show: The student explains in their own words why the numbers are stored first, and how % finds the multiples.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 30 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### A list of numbers

```csharp
List<int> laps = new List<int>();
for (int i = 1; i <= 4; i++)
    laps.Add(i * 100);
Console.WriteLine(string.Join(", ", laps));
```

### Copying only some values

```csharp
List<int> ages = new List<int> { 15, 22, 17, 40 };
List<int> adults = new List<int>();
foreach (int age in ages)
{
    if (age >= 18)
        adults.Add(age);
}
Console.WriteLine(adults.Count);
```

### Nothing left over

```csharp
int minutes = 90;
Console.WriteLine(minutes % 30 == 0);
Console.WriteLine(minutes % 60 == 0);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
