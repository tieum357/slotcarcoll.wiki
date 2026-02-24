Here some explanations about the app !

# Home page

Once running, the home page will be as follow : 

1. For adding a car
2. For spares parts
3. Switch the results view between list and cards
4. the Options
5. Switch langage, FR is default
6. The globals stats : clic on it reduce it and results depends on the filters bellow
7. Filters : labeled by existing cars, and depends on previously selected filters
8. Reset all of them
9. Show favorites cars
10. Show cars needing revision
11. List of all cars, or filtered results

<img width="982" height="1119" alt="01" src="https://github.com/user-attachments/assets/71402082-a197-4168-b377-0bf7c4d9c697" />

For car details, just click on : 

<img width="102" height="77" alt="01b" src="https://github.com/user-attachments/assets/e7a279ea-4ab1-4d69-9478-ccd4acca1f7c" />

# Add a car

Fill in the properties of the car you want to create. Some values are mandatory.

1. Here, you have to choose correct country abreviation : it is used to show the country flag (if no flag displayed once the car is created : bad abreviation !)
2. Here you can choose colors to represent the car number

<img width="853" height="989" alt="02" src="https://github.com/user-attachments/assets/1aabe2bd-6d73-4670-b182-31759555519e" />

Some others properties
<img width="862" height="566" alt="03" src="https://github.com/user-attachments/assets/1c3ba847-a9e4-49b3-9288-19af9eb20b36" />

Once validated, car is created and its form is displayed : 

1. Resume of some main properties
2. Number of the car, with the colors defined
3. Flag
4. Mark car as favorite
5. Mark car as revision needed
<img width="852" height="787" alt="04" src="https://github.com/user-attachments/assets/c276fdef-bbda-46a4-ab10-76c79279786a" />

On the footer you have buttons to Modify, Delete, Go back home
<img width="466" height="83" alt="05" src="https://github.com/user-attachments/assets/fe36e099-8c24-4a53-ba34-03d3f6711527" />

# View list or view cards or view world

By default cars are listed as list view 

<img width="1603" height="276" alt="06" src="https://github.com/user-attachments/assets/03550065-2b55-42f1-8960-50b515f4e323" />

But you can switch as cards view if you prefer 

<img width="322" height="299" alt="07" src="https://github.com/user-attachments/assets/b139ed1f-a4f2-4c37-962c-9cc3e373a796" />

Clicking again show the world map, and you can click on countries for some information

<img width="1108" height="758" alt="22" src="https://github.com/user-attachments/assets/21239144-5f9f-4a56-aa9a-ce54d217a756" />


# Options

1. Save what you just change in this page
2. Reset to default values excepted the 'homepage title'
3. What you want to see on the top of homepage
4. Your track type adjust the records fields available in the grids, and on the car form. Switching between the two options do not delete the values previously filled
5. To adjust the default page width
6. Mass settings allow to adjust the thresholds you want
7. Allow to show/hide columns in the list results

<img width="1123" height="1196" alt="08" src="https://github.com/user-attachments/assets/1d413763-7a8e-4f69-b6bc-46c290256df7" />

Many columns allow to be sorted by clicking on their headers, first click asc, second click desc, third click reset to default 

<img width="161" height="137" alt="11" src="https://github.com/user-attachments/assets/139edf71-7978-4290-b67c-db475b72b679" /> <img width="176" height="101" alt="12" src="https://github.com/user-attachments/assets/78b8dd1f-0048-493d-96f4-46ccd4945ccd" />

# Spare parts

This is a very simple way to list your parts and stock. Actually, no management of parts specifications.

## Parts in use
1. List the parts used by your cars : this is the values filled on each cars that are listed here. You can access directly to the car by clicking on its form icon.
2. Some filters are here to help you
3. Parts type buttons, to focus on specific types
4. Accessing the stock
<img width="1270" height="482" alt="09" src="https://github.com/user-attachments/assets/004ba800-c103-4718-a1aa-eb8f3b3a0296" />

## Stock

Just a simple way to list what you have in stock.

1. Ribbon allow you to add some parts (Type + Reference + Quantity)
2. Global view of stock
3. Adjust quantities by + - delete
4. Go back to parts in use types

_adding an existing Type+Reference part will add the quantity to the existing quantity_

<img width="1229" height="428" alt="10" src="https://github.com/user-attachments/assets/575b064d-e797-43aa-b098-3c215b661810" />

# Updates

In the footer of the home page, you have a link to the changelog. You'll find here your version and its history

<img width="364" height="112" alt="13" src="https://github.com/user-attachments/assets/ee807d91-222b-4e5c-bd90-f5cfb15a064c" />

<img width="629" height="309" alt="14" src="https://github.com/user-attachments/assets/0b7c9cfd-5cb9-4447-b5ea-e69a295591cb" />

# Import/Export - bulk edit cars

On the options page, you'll find two buttons :

<img width="347" height="159" alt="17" src="https://github.com/user-attachments/assets/b39e7945-2016-4027-8f03-0501b776fe31" />

Export XLSX will export the whole collection. Clicking on it open a browse window to choose the destination folder and the name of the file that will be saved.

Then, open the file and you will see that :

<img width="2330" height="130" alt="18" src="https://github.com/user-attachments/assets/e7b21e7a-14f5-4e56-886a-cbf14c480ef2" />

- id : the internal id of the car in the database. It is important because in case of modification in the others columns, this is the id that will be used to identify the car that will be updated.
- others columns : all the caracteritics of the car. Some are mandatory, same thing as creating the car in the UI.
- last column DELETE : if you enter DELETE in the cell, the car will be deleted


So now for sample, I modify this excel file as bellow :

<img width="2314" height="178" alt="19" src="https://github.com/user-attachments/assets/a2dd2513-a45c-4335-8e6a-0e88fff8e5a1" />

- For the first car : I have added DELETE in the last cell, to delete the car with id 9
- I add two new lines for creating two new cars. No id provided because it will be supplied by the database when creating them. I let others cells empty, default values in DB will be applied.

I save the file, I click on the Import button, select the file and validate.

Results are displayed :

<img width="707" height="358" alt="20" src="https://github.com/user-attachments/assets/aefa521f-aaa0-478a-a350-6cab7029337f" />

And I have the two new cars, and the first has been deleted :

<img width="1347" height="403" alt="21" src="https://github.com/user-attachments/assets/8546e6cd-4ee3-4e73-a0cd-09c46247e6de" />



Hope you will enjoy the little app ! 
