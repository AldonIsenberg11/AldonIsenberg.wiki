Welcome to the AldonIsenberg wiki!

Useful tips:

# Creating and implementing SSL cert: Heroku, DNSimple

- Go to DNSimple for the route in question and click "New Certificate":

![DNSimple Settings](https://user-images.githubusercontent.com/23458977/103423353-bed2c500-4b6b-11eb-8e1b-837ac9961e67.png)

- Select "Let's Encrypt"

![Let's Encrypt](https://user-images.githubusercontent.com/23458977/103423417-08231480-4b6c-11eb-81ad-968e5c63a9bd.png)

- Create Cert

![Select Let's Encrypt](https://user-images.githubusercontent.com/23458977/103423438-2557e300-4b6c-11eb-90b5-e42ee50bc3de.png)

- Download Cert bundle and private key for Heroku:

![Heroku cert downloads](https://user-images.githubusercontent.com/23458977/103423457-4587a200-4b6c-11eb-8d62-50860a76c0de.png)

---

- Go to Heroku

- Make sure you are on paid dynos (Found on resources tab)

![Screen Shot 2020-12-31 at 1 31 46 PM](https://user-images.githubusercontent.com/23458977/103423502-8e3f5b00-4b6c-11eb-8f5a-823211054de3.png)
![Screen Shot 2020-12-31 at 1 31 26 PM](https://user-images.githubusercontent.com/23458977/103423501-8da6c480-4b6c-11eb-9768-3888a03047d6.png)

- Go to Settings (settings tab) and scroll down to SSL Certificates, click Congigure SSL

- drag and drop first your cert bundle, then your private key:

![Screen Shot 2020-12-31 at 1 33 29 PM](https://user-images.githubusercontent.com/23458977/103423558-d78faa80-4b6c-11eb-8a4d-695e1e04fbbe.png)![Screen Shot 2020-12-31 at 1 35 29 PM](https://user-images.githubusercontent.com/23458977/103423590-1160b100-4b6d-11eb-8ec8-8c91a6b4260d.png)

That should do it.


![Screen Shot 2020-12-31 at 1 36 56 PM](https://user-images.githubusercontent.com/23458977/103423630-44a34000-4b6d-11eb-8ee1-a7f97af1af5e.png)
