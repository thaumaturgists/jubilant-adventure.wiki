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

# Manual Approval Job

This document describes a job that requires manual approval before proceeding. The job is set up to run on an Ubuntu environment and continuously checks for approval.

## Job Configuration

```yaml
approval:  # This job is for manual approval
  runs-on: ubuntu-latest  
  needs: manual_trigger  # Getting Ready
  steps:
    - name: Wait for Approval
      id: wait_for_approval  # Waiting for Permission
      run: |
        echo "Waiting for approval..."  # Checking for Approval
        # Loop until the approval condition is met  # Looping
        while true; do
          # Check for a specific file or condition
          if [ -f "approve.txt" ]; then  # Getting the Thumbs-Up
            echo "Approval received."
            break
          fi
          echo "Approval not yet received. Waiting..."
          sleep 30  # Wait for 30 seconds before checking again
        done 
```

## Explanation

Imagine you have a robot that helps you with your homework. Sometimes, before the robot can do the next part of the homework, it needs to ask your teacher for permission. This is like getting an "approval."

### How the Robot Works

1. **Getting Ready**: The robot is set up to work on a computer called "Ubuntu." This is just a fancy name for a type of computer system.

2. **Waiting for Permission**: The robot starts a job where it has to wait for the teacher's approval. It says, "I'm waiting for approval!" 

3. **Checking for Approval**: The robot keeps checking to see if the teacher has given permission. It looks for a special note called "approve.txt." This note is like a thumbs-up from the teacher.

4. **Looping**: If the robot doesn't find the note, it says, "Approval not yet received. Waiting..." and then it takes a little break for 30 seconds before checking again. This is like waiting for a few moments before asking the teacher again.

5. **Getting the Thumbs-Up**: Once the robot finds the "approve.txt" note, it says, "Approval received!" and then it can continue with the homework.

### Quick Recap of Annotations

1. **`approval:`** - This job is for manual approval.
2. **`runs-on: ubuntu-latest`** - Getting Ready (setting up the environment).
3. **`needs: manual_trigger`** - This indicates that the job needs a manual trigger to start.
4. **`steps:`** - The steps that the robot (or code) will follow.
5. **`- name: Wait for Approval`** - Waiting for Permission (the robot is now in the waiting phase).
6. **`id: wait_for_approval`** - This is just an identifier for this step.
7. **`run: |`** - This starts the commands that the robot will execute.
8. **`echo "Waiting for approval..."`** - Checking for Approval (the robot announces it's waiting).
9. **`while true; do`** - Looping (the robot will keep checking).
10. **`if [ -f "approve.txt" ]; then`** - Getting the Thumbs-Up (checking for the approval note).
11. **`echo "Approval received."`** - The robot announces it got the approval.
12. **`break`** - This tells the robot to stop checking once it gets approval.
13. **`echo "Approval not yet received. Waiting..."`** - If no approval, it says it's still waiting.
14. **`sleep 30`** - Wait for 30 seconds before checking again.
15. **`done`** - This ends the loop.

In simple terms, this code is like a robot that waits for a teacher's permission before moving on to the next task, checking every 30 seconds until it gets the go-ahead!

This way, you can control how and when your robot (or GitHub Actions) does its work!