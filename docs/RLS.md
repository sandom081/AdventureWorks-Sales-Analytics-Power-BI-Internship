# Row-Level Security — click-by-click

Goal: a regional manager sees only their own region. We do this with a small mapping table and one DAX role.

## 1. Create the user → region mapping table

1. On the **Home** ribbon click **Enter data**.
2. In the grid, add two columns by clicking the `*` column header:
   - Column 1 name: `User Email`
   - Column 2 name: `Region`
3. Add a few rows, for example:

   | User Email | Region |
   |---|---|
   | ayushkrvatsa@gmail.com | North America |
   | manager2@example.com | Europe |

4. Name the table **User Regions** at the bottom and click **Load**.

## 2. Connect it to the Territory table

1. Click **Model view** (left rail, third icon).
2. Find **User Regions** and **Sales Territory**.
3. Drag `User Regions[Region]` onto `Sales Territory[Region]` — this makes a one-to-many relationship.
4. If Power BI says the relationship is many-to-many, double-click it and set the cardinality so **User Regions** is the "one" side.

## 3. Create the role

1. Go back to **Report view**.
2. **Modeling → Manage roles → Create**.
3. Name the role **Regional Manager**.
4. Select the **User Regions** table in that role and click **Add filter**.
5. In the filter value box, replace the default with this DAX expression:

   ```
   [User Email] = USERPRINCIPALNAME()
   ```

6. Click **Save**.

## 4. Test it

1. **Modeling → View as → Regional Manager**.
2. Tick **Other user** and type `ayushkrvatsa@gmail.com`.
3. Check the report: the KPI cards and charts should only show North America.
4. Try the second email and confirm the numbers change to Europe.
5. Click **Stop viewing** when done.

## 5. Save

Press **Ctrl+S**.

## If the numbers do not change

- Check the relationship direction: filter must flow from **User Regions** to **Sales Territory**.
- Make sure the Region values in your mapping table match the Region values in `Sales Territory[Region]` exactly (same spelling and case).
- In View as, use an email that is actually in the mapping table.
