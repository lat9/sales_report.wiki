# Report Generation Options
On initial entry to `Reports :: Sales Report II`, you're presented with the following display:
![image](https://user-images.githubusercontent.com/2685585/235039597-5ea5cf68-6293-4762-847f-707143d46a47.png)
## Gather & Filter Data
In this section of the report-generation options, you identify the filters to be used for the to-be-generated report.

### Date Range
Determine the orders' dates to be included in the report from either one of the date 'presets' or a specific date-range.  When you click on the `Choose Custom` button, you're presented with a starting/ending date range for the report:

![image](https://user-images.githubusercontent.com/2685585/234891112-3aa553d6-1ffa-4844-84e2-d8153c885ef3.png)

... and clicking in either of the date-entry fields brings up a "datepicker" to make it easier for you to choose your custom date-range:

![image](https://user-images.githubusercontent.com/2685585/234891452-2b93706f-47e8-4e72-95f7-f8be72e9b6dd.png)

### Date to be Included
In the **Search Date of...** section, choose either
- _Order purchase_, to select **all** orders purchased in the specified date-range.
- _Assigned status (select below)_, to select **only** orders whose status was changed to the selected order-status in the specified date-range.  Clicking on this choice brings up a drop-down selection so that you can identify the status value you're interested in.

![image](https://user-images.githubusercontent.com/2685585/234894128-f2b0e550-b68e-454a-af07-f103fb3d2b5f.png)

### Specific Products and/or Customers
To limit the report's output to specific products or customers or both, tick the respective checkbox and enter either a comma-separated list of `products_id` or `customers_id` values.

![image](https://user-images.githubusercontent.com/2685585/234895014-a1b8e819-45b1-4c87-a485-8f745ddb5f03.png)

### Specific Payment Methods, Order Status or Manufacturers
Use each of these drop-downs to further filter the results.

![image](https://user-images.githubusercontent.com/2685585/234895366-ded3b4c0-0712-41e8-97d6-1d3242cdb734.png)

## Sort & Specify Results
Use this section of the report to identify the information to be displayed, the timeframe granularity in which the report outputs and the method(s) with which the generated report is to be output.

### Timeframe
Choose the timeframe granularity (**Daily**, **Weekly**, **Monthly **or **Annually**) from the displayed choices, noting that the starting point for the chosen range is the starting date of that range.
 
### Timeframe Sort
For the **Timeframe** chosen, indicate whether the **Oldest** or **Newest** is to be displayed first in the report.

### Displayed Information
Choose what information is to be displayed by the report, one of:
- Timeframe Totals
- Timeframe Totals + Product Line Items
- Timeframe Totals + Order Line Items
- Timeframe Statistics

### Sort Orders By...
If you chose to display `Timeframe Totals + Product Line Items` or `Timeframe Totals + Order Line Items`, choose the **primary** field on which to sort each timeframe.  The sortable fields depend on which information you chose to display and, when displaying the `Order Line Items`, whether you've ticked the **Display Customer's Email Address** checkbox:

![image](https://user-images.githubusercontent.com/2685585/234920158-40899e19-340d-4273-aca8-4a855442b18f.png)
![image](https://user-images.githubusercontent.com/2685585/234920294-b814f215-9556-4e6f-97ae-d9a8c00020f0.png)

### Then Sort By...
If you chose to display `Timeframe Totals + Product Line Items` or `Timeframe Totals + Order Line Items`, choose the **secondary** field on which to sort each timeframe.  The sortable fields depend on which information you chose to display.  See the choices above.

## Generate Report
Once you've selected the information to be included in the report, this section lets you indicate the output format and contains the button through which you start the report's generation.

### Output Format
Choose one of:
- Screen Display (the default).  Displays the results on your display.
- Print Format.  Displays the results in a printable format.
- CSV Export. Generates a CSV (Comma-Separated Value) file that you can save for import to a spreadsheet or accounting program.

### Output Order Total Validation Column
If you've chosen to display `Timeframe Totals + Order Line Items`, this checkbox indicates whether you want to include an additional column that indicates whether an order's total value (as stored in the database) matches the report's calculated value based on the order's `order-total` values also stored.

### Display Customer's Email Address
If you've chosen to display `Timeframe Totals + Order Line Items`, this checkbox indicates whether you want to include the customer's email address _at the time of the order_ when the report is generated.  Ticking this checkbox also enables you to sort the report by email address.

### Show me the money!
This section includes a checkbox where you indicate whether (default) or not to open the report's results in a new window.  The choice you make is remembered for your Zen Cart admin session.  Click the `Show me the money!` button to start the report's generation.