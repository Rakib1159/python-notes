# Python for Beginners — বাংলা ব্যাখ্যাসহ সম্পূর্ণ কোড

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Rakib1159/python-notes/blob/main/Python_Full_Course.ipynb)

**Python for Beginners** কোর্সের (২৩টা চ্যাপ্টার) সব কোড একটা Google Colab notebook-এ, আর প্রতিটা কোড লাইনের বাংলা ব্যাখ্যা, আউটপুট আর চ্যাপ্টারভিত্তিক সারসংক্ষেপ একটা PDF-এ।

My learning notes for the *Python for Beginners* course: every chapter's code in one runnable Colab notebook, plus a Bangla guide PDF with line-by-line explanations, real outputs and chapter summaries.

## ফাইলগুলো

| ফাইল | কী আছে |
|---|---|
| `Python_Full_Course.ipynb` | Chapter 1–20 আর 22-এর সব কোড, শুধু কোড, কোনো কমেন্ট নেই। Colab-এ সরাসরি চালানো যায়। |
| `Python_Bangla_Guide.pdf` | Chapter 1–23-এর সব কোড, প্রতিটা লাইনের বাংলা ব্যাখ্যা, আউটপুট, প্রতি চ্যাপ্টারের শেষে সারসংক্ষেপ আর পুরো কোর্সের এক নজরের সারসংক্ষেপ। |

## কীভাবে চালাবে

1. উপরের **Open in Colab** বাটনে ক্লিক করো।
2. প্রথম সেল থেকে একটা একটা করে **Shift + Enter** চেপে চালাও।
3. `input()` থাকলে সেলের নিচে বক্সে উত্তর লিখে Enter চাপো।
4. গেম শেষে `SystemExit: Bye! 👋` দেখালে সেটা স্বাভাবিক, ভুল না।

Chapter 21 (Weather App) আর Chapter 23 (Flask Web App) চালাতে নিজের কম্পিউটার আর OpenWeatherMap API key লাগে, তাই এই দুইটা শুধু PDF-এ আছে।

## চ্যাপ্টার তালিকা

| # | Chapter | # | Chapter |
|---|---|---|---|
| 1 | Introduction & Setup | 13 | f-Strings |
| 2 | Python Basics | 14 | Modules |
| 3 | Python Operators | 15 | Command Line Arguments |
| 4 | Basic Data Types | 16 | Student Challenge: Arcade |
| 5 | User Input & Control Flow | 17 | Lambda & Higher Order Functions |
| 6 | Lists & Tuples | 18 | Classes, Objects, Inheritance & Polymorphism |
| 7 | Dictionaries & Sets | 19 | Errors & Exception Handling |
| 8 | While Loops & For Loops | 20 | OOP Practice Project: Bank Accounts |
| 9 | Functions | 21 | Virtual Environments & PIP (PDF only) |
| 10 | Recursion | 22 | Working With Files |
| 11 | Scope | 23 | Final Project: Flask Web App (PDF only) |
| 12 | Closures | | |

## চ্যালেঞ্জ

প্রতিটা চ্যাপ্টার শেষ করে নিজে নিজে এই চ্যালেঞ্জটা করার চেষ্টা করো। উত্তর দেওয়া নেই, কারণ নিজে করাটাই আসল শেখা।

| চ্যাপ্টার | চ্যালেঞ্জ |
|---|---|
| 1. Setup | নিজের নাম আর শহর দুইটা ভেরিয়েবলে রেখে প্রিন্ট করো: `Hi, I'm Rakib from Chittagong` |
| 2. Basics | তারকাচিহ্ন দিয়ে নিজের নামের একটা বক্স ব্যানার বানাও, প্রতিটা লাইন আলাদা ভেরিয়েবলে। |
| 3. Operators | একটা সংখ্যা নিয়ে ternary operator দিয়ে প্রিন্ট করো সেটা জোড় না বিজোড় (`%` ব্যবহার করে)। |
| 4. Data Types | `"   pYtHoN is FUN   "` থেকে `strip`, `lower`, `title`, `replace` দিয়ে `Python Is Awesome` বানাও, আর `center()` দিয়ে ৩০ ঘরের মাঝখানে বসাও। |
| 5. Input & Control Flow | নম্বর ইনপুট নিয়ে গ্রেড বলো (80+ → A+, 70+ → A, 60+ → A-, নাহলে Fail)। ভুল ইনপুটে মেসেজ দাও। |
| 6. Lists & Tuples | ৫টা মার্ক লিস্টে রাখো; সবচেয়ে বড় আর ছোটটা বাদ দিয়ে বাকিদের গড় বের করো (`sort`, slicing)। |
| 7. Dicts & Sets | ৩ জন ছাত্রের নাম আর মার্ক dictionary-তে রাখো; যার মার্ক সবচেয়ে বেশি তার নাম প্রিন্ট করো। দুইটা লিস্টের common নাম set দিয়ে বের করো। |
| 8. Loops | `for` আর `range()` দিয়ে যেকোনো সংখ্যার নামতা প্রিন্ট করো; `while` দিয়ে 1 থেকে 100-এর মধ্যে 7 দিয়ে বিভাজ্য প্রথম ৫টা সংখ্যা বের করে `break` করো। |
| 9. Functions | `calc(a, b, op='+')` function বানাও যেটা `+ - * /` করে; `/`-এ শূন্য দিলে `None` ফেরত দেবে। `*args` দিয়ে যেকোনো সংখ্যক মানের গড় বের করো। |
| 10. Recursion | recursion দিয়ে factorial আর countdown (10 থেকে 1) বানাও। base case কোথায় সেটা খেয়াল করো। |
| 11. Scope | একটা global `score` রাখো; `add_point()` function দিয়ে প্রতিবার 10 বাড়াও। `global` বাদ দিলে কী এরর আসে দেখো। |
| 12. Closures | `make_counter()` closure বানাও যেটা প্রতিবার call করলে 1, 2, 3 … ফেরত দেয়; দুইটা আলাদা counter একে অপরকে প্রভাবিত করে কিনা দেখো। |
| 13. f-Strings | একটা ছোট বাজারের রসিদ প্রিন্ট করো: আইটেম, দাম `:.2f` দিয়ে, শেষে মোট আর ১৫% ভ্যাট `:.1%` দিয়ে। |
| 14. Modules | `mymath.py` module বানাও (`area_circle`, `area_rect`), আরেক ফাইল/সেল থেকে import করে ব্যবহার করো। `if __name__ == "__main__":` দিয়ে টেস্ট কোড রাখো। |
| 15. CLI Arguments | `bmi.py -w 60 -h 1.7` এভাবে চলবে এমন প্রোগ্রাম বানাও, `required=True` আর `help` সহ। |
| 16. Arcade | Arcade-এ তৃতীয় গেম যোগ করো: Coin Toss (Heads/Tails), একই closure আর `return` প্যাটার্নে। |
| 17. Lambda | `map` দিয়ে সেলসিয়াস লিস্টকে ফারেনহাইট বানাও, `filter` দিয়ে 30°C-এর বেশিগুলো রাখো, `reduce` দিয়ে সর্বোচ্চ তাপমাত্রা বের করো। |
| 18. Classes | `Student` class (name, marks) আর `average()` method বানাও; `Monitor(Student)` child class-এ `role` যোগ করে `introduce()` override করো। |
| 19. Exceptions | ইউজারের কাছ থেকে দুইটা সংখ্যা নিয়ে ভাগ করো; `ValueError`, `ZeroDivisionError` আলাদা ধরো, `finally`-তে "Done" প্রিন্ট করো। বয়স ঋণাত্মক হলে নিজের `AgeError` raise করো। |
| 20. OOP Project | BankAccount-এ `history` লিস্ট যোগ করো যেখানে প্রতিটা লেনদেন জমা থাকবে, আর `statement()` method সব লেনদেন দেখাবে। |
| 21. venv & pip | নতুন ফোল্ডারে venv বানিয়ে `requests` ইনস্টল করো, `requirements.txt` বানাও, আর তাপমাত্রা সেলসিয়াসে (`units=metric`) দেখাও। |
| 22. Files | একটা `todo.txt` ফাইলে কাজ যোগ (`a`), সব কাজ পড়া (`r`) আর সব মুছে ফেলা (`w`) — তিনটা function বানাও, সব `with` দিয়ে। |
| 23. Flask | Weather অ্যাপে নতুন route `/about` যোগ করো, আর weather পেজে আর্দ্রতা (`humidity`) দেখাও। |

## Credits

- Course and original code: **Dave Gray** — [YouTube playlist](https://bit.ly/dg-beginners-python) · [Original repository](https://github.com/gitdagray/python-course)
- Bangla explanations, notebook and summaries: **MD Rakib Hassan**
