## Steps to Complete
1. Create a View called “forestation” by joining all three tables - forest_area, land_area and regions in the workspace.
2. The forest_area and land_area tables join on both country_code AND year.
3. The regions table joins these based on only country_code.
4. In the ‘forestation’ View, include the following:<br>
&nbsp;&nbsp;* All of the columns of the origin tables<br>
&nbsp;&nbsp;* A new column that provides the percent of the land area that is designated as forest.
5. Keep in mind that the column forest_area_sqkm in the forest_area table and the land_area_sqmi in the land_area table are in different units (square kilometers and square miles, respectively), so an adjustment will need to be made in the calculation you write (1 sq mi = 2.59 sq km).

`CREATE VIEW forestation`
`AS`
`SELECT fa.country_code,`
       `fa.country_name,`
       `fa.year,`
       `fa.forest_area_sqkm,`
       `la.total_area_sq_mi,`
       `r.region,`
       `r.income_group,`
       `(fa.forest_area_sqkm/(la.total_area_sq_mi * 2.59)*100) AS forest_percentage`
       
`FROM forest_area fa`
         `JOIN land_area la`
              `ON fa.country_code = la.country_code AND fa.year = la.year`
         `JOIN regions r`
              `ON la.country_code = r.country_code`
