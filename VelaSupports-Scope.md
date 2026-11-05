## [Documentation](https://github.com/sophialevasseur/CCC---410/wiki/Documentation)

# Scope Details

## Website: 
1. Accounts:
   * homeowners
   * repairers
   * admins

2. Service categories
   * Plumbing
   * HVAC
   * Landscaping
   * Tiling
   * Painting
   * Cleaning Services
      * Carpet cleaning (carpet repair specialist)
   * Carpentry
   * Electrical
   * Household Appliance Repair
      * Fridge
      * Oven
      * Washer/Dryer
      * Dishwasher
   * Car Detailing

3. Repair Request Posts
* For the homeowner to answer/include for Post
   * Description/Category of the job 
   * Image/Video of job
   * Timeline:
   * Initial Rate

* Uploaded from homeowners account automatically
   * First Name
   * Status of job: Open > Pending > In-Progress > Completed
   * Distance EX: X miles away from you
   * List Certifications (Once matched, certs are displayed and viewable on account)

4. Swipe Matching
   * Left > NO
   * Right > YES

5. Contact details shared only after both sides agree
   * Button in chats that both parties can click to share contact details
      * Phone number

6. Two-way reviews only after a completed job
   * Optional... but
      * If a review is not written in the allotted two week time limit, a users account will be limited from the algorithm

7. “New” badge for repairers without reviews
   * Right next to icon (similar to verification symbol)

8. Ask Vela (Q&A)
   * Full page dedicated to asking questions about what VelaSupports

9. Blog of how-to guides
   * Full page dedicated to short learning guidance from users 
      - ask questions (button) "what category does this fit"
      - Question gets submitted to the page 
      - Users can reply at their own leisure

10. admin moderation.

11. Preferences: 
   * Worker Gender
      * Men
      * Women
      * Other
      * Everyone
   * Distance
      * Set a range


## Security
1. Hashed passwords
2. MFA on every account
3. Active Directory and Group Policy for staff and admin accounts
4. Certificate authority for internal encrypted connections

## Infrastructure
1. Next.js and PostgreSQL in Docker
2. One-command setup, backups, and the ability to move the site to another server.