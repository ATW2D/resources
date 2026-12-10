# Comment-to-DM: send your guides automatically with Meta Business Suite

When someone comments a keyword on one of our Reels, Instagram sends them a private message (a DM) automatically. This
page explains how we set that up at ATW 2D using **Meta Business Suite's own built-in automation**. It's free, and it
needs no extra app, no code, and no third-party tool such as ManyChat.

Throughout this page, each part is marked:
- ✅ **Verified:** we set it up and tested it ourselves;
- 🔜 **Planned:** the next step, not tested yet.

---

## How it works

```mermaid
flowchart LR
    A[Viewer watches a Reel] --> B[Comments the keyword]
    B --> C[Meta Business Suite<br/>comment-to-message automation]
    C --> D[Private Instagram DM]
    D --> E[Link to the guide on GitHub]
    E --> F[Viewer opens the guide]
```

1. A viewer watches an ATW 2D Reel.
2. The Reel asks them to comment a keyword.
3. Meta Business Suite spots the keyword.
4. Meta sends that person a private DM automatically.
5. The DM contains a short message and a link to the guide, hosted on GitHub.

**Status:** steps 1–4 are ✅ verified with a test keyword and a test message. Sending the GitHub link (step 5) is 🔜
planned.

---

## What you need
- An Instagram **professional account** (Business or Creator).
- A **Facebook Page** for your brand. Meta's automation works through a Page connected to your Instagram account.
- A **Meta Business Portfolio** (formerly called Business Manager). It's free.
- Your **existing personal Facebook profile**, which acts as the administrator. You don't need a new Facebook profile.
- A computer with a web browser. Business Suite's settings are easiest on a desktop.
- A **second Instagram account** for testing. Use a friend's account or a spare one, not the business account itself.

> Meta renames buttons and menus from time to time. If a label below doesn't match exactly, look for the closest one.
> Help is in the [Meta Business Help Center](https://www.facebook.com/business/help).

---

## Step 1: Create the Business Portfolio ✅
1. Go to [business.facebook.com](https://business.facebook.com) and log in with your personal Facebook profile.
2. Create a Business Portfolio with your brand's name. (Ours is named after the brand: *ATW2D*.)
3. Your profile becomes its admin, with full access to everything you add.

## Step 2: Create the Facebook Page and add it to the portfolio ✅
1. If you don't have a Facebook Page for your brand yet, create one. (Ours is called *ATW2D*.)
2. Open **Business Settings** in your portfolio, then **Accounts** → **Pages**, and add the Page to the portfolio.

## Step 3: Connect your Instagram account to the Page ✅
1. Connect your Instagram professional account to the Facebook Page. You can do this from the Page's settings
   (linked accounts) or from **Business Settings** → **Accounts** → **Instagram accounts**.
2. Log in to Instagram when asked. Use only Meta's own login window, and never type your Instagram password into any
   other website.
3. **Check it:** in Business Settings, confirm that the Page and the Instagram account both appear and are linked to
   each other. We checked this in our own Business Settings.

## Step 4: Create the automation ✅
In Meta Business Suite, go to:

**Inbox → Automations → Create automation → Comment to message**

Our first test used these settings:

| Setting | Our test value |
|---|---|
| Automation name | ATW Main - Test |
| Channel | Instagram |
| Keyword | `TESTATW` |
| Trigger | A comment on an Instagram post or Reel |
| Action | Send a private Instagram DM |
| Message type | Automated private reply |

Our test message:

> Hey! Thanks for engaging with ATW 2D.
>
> This is an automated test message. If you've received this, our Instagram comment-to-DM automation is working!
>
> — ATW 2D

Save the automation and **switch it on**.

**Tips**
- Use an unusual keyword for testing, such as `TESTATW`, so it isn't set off by ordinary comments.
- It's good practice to say the message is automated.
- Business Suite can also post a **public reply** to the comment. We haven't confirmed that this part works yet
  (🔜).

## Step 5: Test it ✅
1. Make sure the automation is switched on.
2. From your **second** Instagram account, open one of your Reels.
3. Comment the exact keyword: `TESTATW`.
4. Open that second account's DM inbox.
5. Check that the automated message has arrived.

**Our result: ✅ success. The automated DM arrived immediately after the test comment.** The basic comment-to-DM flow
works.

What this test did **not** cover: link delivery, public comment replies, follow-up sequences and tracking. Those are
listed under [What's next](#whats-next-planned).

---

## Step 6: Host your guides on GitHub 🔜
We host our guides in a public GitHub repository called **resources** on the **ATW2D** GitHub account. It starts with
a folder named `atw-2d/`.

The plan for every guide:
1. Write the guide.
2. Publish it in the public repository.
3. Copy its web address (URL).
4. Put that URL in the automation's DM message.
5. In the Reel, ask viewers to comment the keyword for that guide.
6. The guide is then delivered automatically by DM.

**Status:** the repository exists ✅. Sending a GitHub link through the automation hasn't been tested yet 🔜. When you
test it, check that:
- the link in the DM can be tapped;
- it opens the right page on a phone;
- the page is public (try it while logged out of GitHub).

---

## Troubleshooting

These are general things to check. Apart from the successful test above, none of them have happened to us yet.

| Problem | Things to check |
|---|---|
| No DM arrives | Is the automation switched on? Is the channel set to Instagram? Did the comment use the exact keyword? Did you comment from a **different** account from the business account? |
| The automation option doesn't appear | Is the Instagram account a professional account, and is it connected to the Facebook Page in Business Settings? |
| It works for some people but not others | Try the keyword in different capitals ("setup" vs "SETUP"). Some users report the keyword matching is case-sensitive, so add the common variants if needed. |
| The DM arrives, but the link doesn't open | Is the GitHub repository public? Open the link while logged out of GitHub to check. |
| You want to stop it | Switch the automation off in **Inbox → Automations**. |

**Meta's limits for automated private replies:** Meta's developer documentation says a business can send **one**
private reply per comment, within **7 days** of the comment, and can't use it to message people who didn't comment.
Keep the flow simple: one keyword, one helpful message.

---

## What's next (planned)
These are plans, not working features yet:
- 🔜 Replace the test message with the real guide message and its GitHub link.
- 🔜 Use a different keyword for each guide (for example `SETUP` for the setup guide).
- 🔜 Test that the GitHub link is delivered and opens correctly.
- 🔜 Check whether the optional public comment reply works.
- 🔜 Write a repeatable checklist for every new ATW 2D Reel: keyword, message, link, test.
- 🔜 Later, consider connecting the separate ATW 2D WorkLab Instagram account.

## Notes
- Everything here was set up through Meta Business Suite's normal screens. No API, custom code or third-party
  automation tool is involved.
- Business Suite's built-in automation doesn't necessarily have every feature that paid automation platforms offer.
  Test each feature before you rely on it.
- Never share your passwords or access tokens, and never connect any tool that asks for your Instagram password
  outside Meta's own login window.
