# Muhammed Paşa

I build web apps with React and ASP.NET Core. Away from the browser, I write interpreters and connect Raspberry Pis to Arduinos.

[LinkedIn](https://www.linkedin.com/in/muhammed-pasa/) · [All repositories](https://github.com/M-Pasa?tab=repositories)

## Selected work

### [FitLang](https://github.com/M-Pasa/PL_Project)

I wrote a language for planning workouts and meals. Its type checker lets you add grams to kilograms, but catches `kg + kcal` before the Java interpreter runs.

<details>
<summary>See a workout in FitLang</summary>

```text
workout "Push Day" {
    exercise "Bench Press"    { sets: 4, reps: 6, weight: 80 kg }
    exercise "Overhead Press" { sets: 3, reps: 8, weight: 50 kg }
    progress weight 2.5 kg/week
}
```

[Read the full program](https://github.com/M-Pasa/PL_Project/blob/main/samples/valid_01_full.fl)

</details>

### [Enterprise TMS](https://github.com/M-Pasa/enterprise-tms-showcase)

A task management system for teams across multiple sites. When a worker submits inspection photos, the ASP.NET Core API picks the next reviewer based on the task’s status and the roles of its creator and assignee.

[Follow an exit sign inspection through approval](https://github.com/M-Pasa/enterprise-tms-showcase/blob/main/docs/workflow-walkthrough.md)

### [AgroAI](https://github.com/AgroAI-Systems/agroai-vlm-based-autonomous-robot)

Our team built a robot that stops at each plant in a row. A Raspberry Pi classifies the plant locally while an Arduino controls the robot’s movement.

### [Learnify](https://github.com/M-Pasa/Learnify-Platform)

A course platform where students can invite friends to enroll together at a discount. Instructors schedule live classes, publish recordings, and track enrollment.

[Explore the platform architecture](https://github.com/M-Pasa/Learnify-Platform#architecture)

### [Melody Guessing Game](https://github.com/M-Pasa/Melody-Guessing-Game)

Two players use buttons to identify a tune played on a buzzer. A console written in C runs the game and talks to an Arduino over a serial connection.
