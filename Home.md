Welcome to the Seaborn wiki!

# Seaborn and Pyplot from Matplot.lib are used for presenting the data

      ##### Sketching Graphs
     #
    import pandas as pd
    import requests
    from io import StringIO
    import seaborn as sns
    import matplotlib.pyplot as plt

     # Define the URL of the Iris dataset in CSV format
     url = "https://raw.githubusercontent.com/mwaskom/seaborn-data/master/iris.csv"

     # Use requests to fetch the dataset
     response = requests.get(url)

     # Read the CSV data into a DataFrame
     iris = pd.read_csv(StringIO(response.text))

     # Now you can use the dataset as usual
     iris.head()
<img width="448" alt="Screen Shot 2024-01-13 at 4 04 32 PM" src="https://github.com/mousavibehnam85/Seaborn/assets/154640858/4a0881fa-29a3-43e6-9da8-9b3fc320981d">

     iris.describe()

 
<img width="438" alt="Screen Shot 2024-01-13 at 4 05 08 PM" src="https://github.com/mousavibehnam85/Seaborn/assets/154640858/c3f8bfa6-0e94-43ef-a806-f9474029cf25">


     sns.pairplot(iris, hue='species')
     plt.show()

<img width="748" alt="Screen Shot 2024-01-13 at 4 07 31 PM" src="https://github.com/mousavibehnam85/Seaborn/assets/154640858/3a3a874e-2998-466b-a539-a572e57eff85">

     iris.hist(edgecolor='black', linewidth=1.2)
     plt.show()
<img width="368" alt="Screen Shot 2024-01-13 at 4 08 21 PM" src="https://github.com/mousavibehnam85/Seaborn/assets/154640858/09e1e51b-b512-41f8-b345-c1f799943a3b">

     iris.groupby('species').mean()

<img width="316" alt="Screen Shot 2024-01-13 at 4 09 02 PM" src="https://github.com/mousavibehnam85/Seaborn/assets/154640858/201af88f-c9cc-4aa8-a142-480cabc24d6b">
