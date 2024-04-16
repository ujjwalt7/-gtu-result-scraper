# gtu-result-scraper

I built this project to get some serious hands-on experience with web automation and integrating Optical Character Recognition (OCR)! `gtu-result-scraper` is an automated script that uses **Selenium** and **Tesseract OCR** to pull GTU results—the main challenge being the need to bypass a tricky text-based captcha.

## What You Need

To get this running, you'll need a few key tools installed:

*   Python 3
*   Tesseract OCR (The brains behind the text reading)
*   Selenium (For browser automation, works best with Firefox and Gecko Driver)

## Getting Started

First, you need to grab these required pieces.

1.  **Install Tesseract OCR:**
    You can download and install the executable from the official Tesseract repo.
    > `Tesseract OCR`: https://github.com/tesseract-ocr/tesseract/releases/tag/4.1.1

2.  **Install Python Libraries:**
    ```bash
    pip install pytesseract selenium Pillow
    ```

3.  **Gecko Driver:**
    I've included the Gecko Driver executable in the repo, but depending on your system setup, you might need to manually add it to your system's PATH.

## How I Run It

To use the scraper, make sure to change the result URL in `scraper.py` if needed, and populate the `enrs` list with the enrollment numbers you want to check.

Then, simply run the main file:

```bash
python scraper.py
```

## The Captcha Challenge (My OCR Learning Curve)

GTU uses text and digit captchas, which makes them theoretically susceptible to OCR. The problem? They draw a distracting line right through the center of the characters! This was the core problem I had to solve using Python image manipulation.

I had to use Pillow to detect and wipe that black line out before Tesseract could read it.

#### Before:
![Before](/before.jpg "Before line is removed")

I found that the Y co-ordinate of the line is a bit sensitive to the browser's viewport. On my machine, the line was consistently located between rows 68 and 73. If you run into issues, you might need to open a sample captcha image in a tool like Paint and figure out the exact row coordinates for the black line and update the values in the `text_captcha()` function inside `scraper.py`.

#### After:
![After](/after.jpg "After line is removed")

Once the line is gone, OCR works great! Since the success rate isn't *always* 100%, I built the scraper to automatically retry when the captcha is incorrectly parsed.

## Output

The script appends all results to a CSV file named `data.csv`.

> **Note:** Since enrollment numbers are 12 digits long, if you open the CSV in Excel, it will try to convert them to exponential format! Make sure to adjust the column formatting in Excel to prevent the original enrollment number from getting lost.

## If the Script Gets Stuck

I noticed that sometimes the script freezes while attempting a captcha over and over again. I think this happens when the GTU website just can't keep up with the speed of the script.

If it freezes, the easiest fix is to manually hit the captcha reset button (the refresh icon next to the image) on the headless browser window that Selenium controls. That usually gets it moving again!