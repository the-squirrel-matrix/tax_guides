# Example of How to Complete QEF Election

This document walks the reader through an example of how to track holdings of a Canadian ETF for QEF reporting.

If you ever sell any shares, it gets a bit more complicated. So for now, we’ll assume a simple case of buy-and-hold.

This example uses VCN, which does not have underlying PFICs in its holdings. For ETFs that hold other ETFs in their holdings, the reporting can get much more complicated.

## Example: Multiple purchases of VCN

### Purchase transactions 

Suppose in 2025 you made 3 separate purchases of shares of VCN:

| Transaction date | Transaction type | Symbol | Quantity | Price per share (CAD) | Total (CAD) | Commission/Fee (CAD) | Net (CAD) |
| :---- | :---- | :---- | ----- | ----- | ----- | ----- | ----- |
| 1 April 2025 | Buy | VCN | 500 | 48.31 | 24,155.00 | 10.00 | 24,165.00 |
| 2 July 2025 | Buy | VCN | 100 | 54.77 | 5,477.00 | 10.00 | 5,487.00 |
| 2 Sept 2025 | Buy | VCN | 100 | 58.53 | 5,835.00 | 10.00 | 5,845.00 |

With these transactions, you now have three separate lots of shares purchased at three different times and each having its own cost basis. The cost basis of each lot must be tracked separately. 

### Cost Basis and Exchange Rates

For your US taxes, you must determine the cost basis of each lot in USD. The IRS does not provide explicit guidance on what exchange rate to use, other than to use the “*prevailing*” exchange rate at the time of the transaction. You can use whatever authoritative source for the exchange rate that you’d like, as long as you are consistent in which rate you use.

I personally use the Bank of Canada daily exchange rates (available here: [https://www.bankofcanada.ca/rates/exchange/daily-exchange-rates/](https://www.bankofcanada.ca/rates/exchange/daily-exchange-rates/)). 

Here is the relevant exchange rate data from the Bank of Canada for the transaction dates above.

| Date | USD |
| :---- | :---- |
| 2025-04-01 | 1.4348 |
| 2025-07-02 | 1.3622 |
| 2025-09-02 | 1.3789 |

Now use the “Net” value from the table above to obtain the cost basis for each lot of VCN shares you own. (The “original cost basis” of the lot is the net amount that you paid for the shares on the day of the transaction.)

| Lot number | Symbol | Quantity | Date acquired | Total cost (CAD) | FX | Original cost basis (USD) |
| :---- | :---- | ----- | :---- | ----- | ----- | ----- |
| 1 | VCN | 500 | 2025-04-01 | 24,165.00 | 1.4348 | 16,842.07 |
| 2 | VCN | 100 | 2025-07-02 | 5,487.00 | 1.3622 | 4,028.04 |
| 3 | VCN | 100 | 2025-09-02 | 5,845.00 | 1.3789 | 4,238.89 |

### Computing Pro Rata Share of the Fund’s Income

Now we must fetch the Fund’s “Annual Information Statement” (AIS) that has all the information you need to make a QEF election for your PFIC holdings. The 2025 AIS for VCN can be found [here](https://www.vanguard.ca/content/dam/intl/americas/canada/en/documents/VCN_9561_PFIC_032026.pdf). I’ve copied the relevant information from that statement into the table below. 

| Fund  | Ordinary earnings (USD) | Net capital gains (USD) | Cash/property distributions (USD) |
| :---- | :---- | :---- | :---- |
| Vanguard FTSE Canada All Cap Index ETF | 0.0029141901 | 0.0051407429 | 1.0439713802 |

These are “per share per day” amounts as determined by the fund. Here is a brief description of what each of these mean.

| Value | Description |
| :---- | :---- |
| Ordinary earnings | Represents the total amount of dividends that the Fund received from its underlying holdings over the course of the year, divided by the total number of shares and the total number of days in the year. |
| Capital gains | Represents the net capital gains (from selling underlying holdings due to rebalancing) that the Fund earned during the course of the year, divided by the total number of shares and the total number of days in the year. |
| Cash/property distributions | Represents the total value of cash that was distributed to shareholders for each share during the course of the year.  (This is NOT a “per day” amount like the other two values, rather it is the total amount over the course of the year.) |

For each lot, there are three things to compute:

1. Your share of the Fund’s ordinary income arising from that lot.  
2. Your share of the Fund’s capital gains arising from that lot.  
3. The net amount of cash/property distributions that you are deemed to have received from that lot.  
   

For each lot, to compute your total pro rata share of the Fund’s earnings, you must multiply the “per share per day” amounts in the table by both:

* the total number of shares in that lot, and  
* the number of days during that year that you owned those shares. 

Note that the “cash/property distributions” is NOT per day, but aggregated over the entire year. To compute the effective value of cash/property distributed to you from a lot, you must divide by the number of days in the year (usually 365).

First, let’s compute the total number of days that each lot of shares was owned in 2025\. (Assuming you did not sell any shares in 2025, none of these lots have been sold and thus have a blank “Date sold.”)

| Lot \# | Symbol | Quantity | Date acquired | Date sold  | Number of days owned in 2025 |
| :---- | :---- | ----- | :---- | :---- | ----- |
| 1 | VCN | 500 | 2025-04-01 | \- | 275 |
| 2 | VCN | 100 | 2025-07-02 | \- | 183 |
| 3 | VCN | 100 | 2025-09-02 | \- | 121 |

Now, for each separate lot, we can multiply the “Number of days owned in 2025” by each of the columns in the Fund’s Annual Information Statement.

For example, for Lot 1:

* Pro rata Ordinary earnings \= 500 x 0.0029141901 x 275 \= 400.70  
* Pro rata Net capital gains \= 500 x 0.0051407429 x 275 \= 706.85  
* Effective Cash/property \= 500 x  (1.0439713802 / 365\) x 275 \= 393.27

Computing this for all lots, we have the following table.

| Lot \# | Symbol | Quantity | Pro rata Ordinary earnings (USD) | Pro rata Net capital gains (USD) | Cash/property distributions (USD) |
| :---- | :---- | :---- | ----- | ----- | ----- |
| 1 | VCN | 500 | 400.70 | 706.85 | 393.27 |
| 2 | VCN | 100 | 53.33 | 94.08 | 52.34 |
| 3 | VCN | 100 | 35.26 | 62.20 | 34.61 |
| Totals: |  |  | 489.29	 | 863.13 |  |

This now has (almost) all of the information that you need to complete your Form 8621 for your VCN holdings. The important numbers for reporting your income on Form 8621 are the “Total” amounts for both Ordinary earnings and Capital gains income. 

(Note: The “Cash/property distributions” amount is not important yet. It is not needed for reporting pro rata QEF income on Form 8621\. But it is necessary for tracking the cost basis, which we’ll discuss later.) 

The important numbers for filling out Form 8621 are:

* Your pro rata Ordinary earnings from VCN (goes on line 6a): 489.29  
* Your pro rata Net capital gains from VCN (goes on line 6a): 863.13

### Completing Form 8621 and Making the QEF Election

Now we are ready to complete Form 8621\. 

The first part is the information section. Complete your personal information, and add the Fund’s information.  
![Form 8621: Infmormation][image1]

For Part I:

* Line 1: I’m not really sure what to put for “Description of each class of shares held by the shareholder.” The text box isn’t very big and you have to put something, so just put something to indicate that each share is one unit of the ETF.  
* Line 2: The IRS standard for indicating when shares were acquired on more than one different date is to put “various.”  
* LIne 3: The total number of shares owned at the end of the tax year (700 in this case).  
* Line 4: You must determine the total value of shares that you owned at the end of the year. In this example, you owned 700 shares at the end of Dec 31, 2025, and the market value on that day was roughly $64.50 CAD. Using the Bank of Canada exchange rate on that day (1.3706), this is \~$47.06 USD per share, which means the total value of your VCN holdings is $32,942 USD. This is in the range from $0 \- 50,000.  
* Line 5: You can likely ignore this (unless you are doing a §1291 purge).

![Form 8621: Part I][image2]

Part II is where you make the QEF election. You make only the election to treat the PFIC as a QEF.

![Form 8621: Part II][image3]

Part III is where you include your pro rata share of the Fund’s income, as computed above. You include your share of the Ordinary income and the Capital gains on lines 6a and 7a respectively. These values are carried down to lines 6c and 7c.

![Form 8621: Part III][image4]

That’s it, you're done with Form 8621\!

### Year-end Lot Summary and Cost Basis Adjustments

Finally, you must properly track the updates to the cost basis of each of your lots. This is to assist you in properly tracking your capital gains for when you eventually sell your shares.

The rules for cost basis tracking are as follows:

* The cost basis of each lot is adjusted *upward* by:  
  * The Ordinary earnings associated with that lot  
  * The Net Capital Gains income associated with that lot.  
* The cost basis of each lot is adjusted *downward* by:  
  * The net value of the distributions that you received from holding that lot.

Later when you sell, your capital gains are determined by: 

	(The proceeds from selling) minus (the final adjusted cost basis when you sell)

The upward basis adjustments ensure that, when you do eventually sell, you will not be double taxed on the Ordinary income and Capital gains income that you report in this year. The downward basis adjustments ensure that you are properly taxed on the actual distributions you received in this year. 

Now let's use the information from the previous sections to compute the net basis adjustment per lot.

|  |  |  | A | B | C | (A+B-C) |
| :---- | :---- | :---- | ----- | ----- | ----- | ----- |
| Lot \# | Symbol | Quantity | Pro rata Ordinary earnings (USD) | Pro rata Net capital gains (USD) | Pro rata Cash/property distributions (USD) | Net basis adjustment per lot  |
| 1 | VCN | 500 | 400.70 | 706.85 | 393.27 | 714.28 |
| 2 | VCN | 100 | 53.33 | 94.08 | 52.34 | 95.07 |
| 3 | VCN | 100 | 35.26 | 62.20 | 34.61 | 62.85 |

Finally, we use the per-lot basis adjustments to update the cost basis of each lot. The final column represents the cost basis of each lot at the end of December 31, 2025\. It is not reported anywhere on your 2025 taxes. Carry this forward and use it to keep track of your lots that you own in 2026 when filing your 2026 taxes.  
**End of Year Lot Report**

| Lot \# | Symbol | Quantity | Date acquired | Date sold  | Initial cost basis (USD) | Basis adjustment (USD) | End-of-Year adjusted cost basis (USD) |
| :---- | :---- | :---- | :---- | :---- | ----- | ----- | ----- |
| 1 | VCN | 500 | 2025-04-01 | \- | 16,842.07 | 714.28 | 17,556.35 |
| 2 | VCN | 100 | 2025-07-02 | \- | 4,028.04 | 95.07 | 4,123.11 |
| 3 | VCN | 100 | 2025-09-02 | \- | 4,238.89 | 62.85 | 4,301.74 |

The “End-of-Year adjusted cost basis” values are what you should use for the initial basis of these lots at the start of the next tax year.

[image1]: <images/image1.png>

[image2]: <images/image2.png>

[image3]: <images/image3.png>

[image4]: <images/image4.png>
