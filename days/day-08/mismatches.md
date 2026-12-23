# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

## Mismatch 1: Finance amount

- **The guide says:** The Finance CSV `amount` column contains the premium in rupees.
- **What I saw (and the command):** I ran `python3 pull_claim.py C-1204`. The output showed `Rs 18,45,000`, but the correct premium was `Rs 18,450`. The amount in the CSV was stored in paise, not rupees. Dividing the amount by 100 gave the correct value.
- **What would go wrong if we trusted the guide:** The handler could misunderstand the premium paid by the customer and make an incorrect decision during claim processing.

## Mismatch 2: CustomerHub policy start date

- **System:** CustomerHub and PolicyMaster.
- **The guide says:** CustomerHub's `policy_start` is copied from PolicyMaster and IT keeps it updated, so both systems always show the same start date. It also says we can read the date from either system.
- **What I saw (and the command):** I ran `python3 pull_claim.py C-1208`.

  - CustomerHub policy start: `2021-10-01`
  - PolicyMaster policy start: `01/10/2026`

  The dates are different. According to the IT guide, PolicyMaster is the trusted source for policies and what they cover.
- **What would go wrong if we trusted the guide:** If the handler trusts CustomerHub's date, they may believe the policy started in October 2021 and that the 24-month waiting period for joint replacement has been completed. This could lead to approving an ineligible claim of Rs 3,40,000. The handler must verify the policy start date using PolicyMaster.

## Mismatch 3: PolicyMaster call limit

- **System:** PolicyMaster.
- **The guide says:** PolicyMaster allows 60 calls per minute for all users together.
- **What I saw (and the command):** I ran `python3 check_limit.py` twice, waiting one minute between runs.

  - First run: [Enter successful calls before first refusal].
  - Second run: [Enter successful calls before first refusal].
  - HTTP status code: [Enter actual status code].

- **What would go wrong if we trusted the guide:** Our program may send too many requests to PolicyMaster. On a busy Monday morning, this could cause requests from claims handlers and branch offices to be refused. This could delay claim processing and affect other teams that depend on PolicyMaster.
