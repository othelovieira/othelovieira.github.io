# Setting Up Mission Python - macOS Edition

<p align="center">
  <img src="/assets/images/posts/MissionPython.jpg"
       alt="Mission Python book cover"
       width="300">
</p>

A few years ago, I picked up a copy of [Sean McManus's *Mission Python: Code a Space Adventure Game*](https://www.sean.co.uk/books/mission-python/index.shtm) from [No Starch Press](https://nostarch.com/missionpython).

In my opinion, it's still a great book for getting into game development with Python and Pygame Zero.

The book provides instructions for setting up the development environment on Windows and Raspberry Pi, but as a macOS user, I decided to document the steps needed to get everything running on a Mac.

I've revisited my original guide to update the installation process and keep things as simple as possible.

## Python Version

The original *Mission Python* book recommends Python 3.6.6. For this updated guide, I'll be using Python 3.13.17, which I've successfully tested on an Apple Silicon M1 Mac.

The aim is to keep the installation process as straightforward as possible so you can get started with the book.

## Installing Python 3.13.17

Download Python 3.13.17 from the [official Python website](https://www.python.org/downloads/macos/).

Once downloaded, double-click the installer and follow the on-screen instructions.

After installation, open Terminal (press `Cmd + Space`, type `Terminal`, and press Enter).

To check that Python has installed correctly, enter:

```bash
python3 --version
```

You should see:

```text
Python 3.13.17
```

You can also check which Python version is been used by entering:

```bash
which python3
```

That's it! Python is installed, and we're ready for the next step.

## Installing Pygame Zero

Mission Python uses Pygame Zero to create the game.

Open Terminal and enter:

```bash
pip3 install pgzero
```

Once the installation has completed, check that Pygame Zero is installed:

```bash
pip3 show pgzero
```

You should see information about the installed package, including its name and version.

## Testing Pygame

Before continuing, let's check that Pygame is working correctly.

Open Terminal and enter:

```bash
python3 -m pygame.examples.aliens
```

This launches a small arcade game included with Pygame.

If the game opens and runs correctly, Pygame is working!

Close the game when you're finished.

That's it! We're now ready to download and run Mission Python.

## Downloading and Running Mission Python

Now that Python and Pygame Zero are installed and working, we're ready to start our adventure.

Download the Mission Python code files from [Sean McManus's Mission Python website](https://www.sean.co.uk/books/mission-python/index.shtm).

Once downloaded, unzip the file into your Downloads folder.

### Running Mission Python

Open Terminal (press `Cmd + Space`, type `Terminal`, and press Enter).

Navigate to your Downloads folder:

```bash
cd ~/Downloads
```

Next, navigate to the `escape` folder:

```bash
cd escape
```

Now launch Mission Python:

```bash
pgzrun escape.py
```

If everything has been installed correctly, the game should launch.

You're now ready to begin your adventure with Mission Python!

<br>

<div align="center">
  This post was written with ❤️ and ☕️
</div>
