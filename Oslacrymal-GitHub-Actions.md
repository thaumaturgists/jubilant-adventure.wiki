# Oslacrymal GitHub Actions: Normalcy Pausing and Controlling Workflows

## 1. Disabling the Workflow

Imagine you have a robot that does chores for you every day. Sometimes, you might want the robot to take a break. Disabling a workflow is like telling the robot, "Hey, you don’t have to do any chores for a while."

### How to Do It:
- Go to your GitHub repository (think of it as your special place where you keep all your projects).
- Click on the "Actions" tab (this is where you can see all the chores your robot can do).
- Find the specific workflow (the chore) you want to pause.
- Click on it, and then look for the three dots (like a menu) in the corner.
- Choose "Disable workflow" (this tells the robot to stop working on that chore).

---

## 2. Using Workflow Dispatch

Now, let’s say you want to control when your robot does a specific chore. You can set it up so that the robot only works when you press a button. This is called "workflow dispatch."

### How to Set It Up:
You write a special note (called a YAML file) that tells the robot when to work. In this note, you say, "Only do this chore when I press the button."

Here’s a simple .yaml example:

```yaml
name: Manual Trigger Workflow

on:
  workflow_dispatch:  # This means "only work when I say so"

jobs:
  build:  # This is the name of the chore
    runs-on: ubuntu-latest  # This tells the robot what kind of machine to use
    steps:  # These are the steps the robot will follow
      - name: Checkout code  # First step: get the stuff it needs
        uses: actions/checkout@v2  # This is like saying "go get my toys"
      - name: Run a script  # Second step: do the actual chore
        run: echo "This is a manual trigger workflow."  # This is what the robot says when it finishes
```

---

## 3. Conditional Execution

Sometimes, you might want your robot to do a chore only if certain things are true. For example, "Only clean my room if it’s messy." This is called conditional execution.

### How It Works:
- You can add rules in your note that say, "If this condition is true, then do the chore."
- This way, the robot checks if it should work or not based on what’s happening.

---

## 4. Pausing a Job

If you want to pause a specific job (like a chore) temporarily, you can add a step that says, "Wait for my approval before continuing." This is like telling your robot, "Finish this part, but wait for me to say it’s okay to keep going."

### How to Do It:
- You can set up a special step in your workflow that requires you to give a thumbs-up before the robot continues.

---

## Summary

So, in summary:
- **Disabling a workflow** is like telling your robot to take a break.
- **Using workflow dispatch** is like having a button that you press to make the robot work.
- **Conditional execution** is like giving the robot rules about when to do chores.
- **Pausing a job** is like making the robot wait for your approval before it continues.

This way, you can control how and when your robot (or GitHub Actions) does its work!