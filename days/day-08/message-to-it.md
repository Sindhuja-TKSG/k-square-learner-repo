# Message to Farhan Ali, IT Manager

Write a short message (8 to 12 lines) to Farhan about what you found. It should be easy to say yes to.

**A good message:**

- Starts with thanks, and what you were doing.
- Gives each mismatch as a fact: what the guide says, what you saw, and how he can check it in one minute.
- Does not blame anyone. Guides get old.
- Asks one clear question for each mismatch.
- Asks for nothing more than you need (read-only, a test copy, an end date).

---

> _Your message here._
> Hi Farhan,

Thank you for sharing the IT guide. I was reviewing it as part of the Day 8 claims integration exercise and noticed three differences.

1. **Finance:** The guide says amounts are in rupees, but C-1204 showed Rs 18,45,000 instead of Rs 18,450; could you confirm whether the CSV amount is stored in paise?
2. **CustomerHub:** The guide says its policy start date always matches PolicyMaster, but C-1208 showed 01-Oct-2021 in CustomerHub and 01-Oct-2026 in PolicyMaster; could you confirm PolicyMaster as the trusted source?
3. **PolicyMaster:** The guide mentions a limit of 60 calls per minute; our `check_limit.py` test showed [actual result]; could you confirm the current call limit?

Would it be possible to review these details and let us use a read-only test copy if further validation is needed?

Thanks for your time.
