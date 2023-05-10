## Procedures:
#### **We will be initially installing multiple libraries**
In the terminal of the IDE you are using, write the following commands one by one<br>
pip install pyyaml<br>
![1](https://github.com/bounswe/bounswe2023group4/assets/52269552/7c7496ed-4a16-40b2-9351-794b8fe91e93)<br>
pip install uritemplate<br>
![2](https://github.com/bounswe/bounswe2023group4/assets/52269552/5e76f943-e5b0-4719-bd89-eb787e3c5765)<br>
#### **Go to urls.py in the API folder**
![3](https://github.com/bounswe/bounswe2023group4/assets/52269552/bf170fb5-3c81-4318-98e0-98efdeed28d5)<br>
#### **add the following line**
from rest_framework.schemas import get_schema_view<br>
![4](https://github.com/bounswe/bounswe2023group4/assets/52269552/ef888e1a-595b-463d-8af1-ed68e2105bed)<br>
#### **Add the following line in urlpatterns**
path('api_schema',get_schema_view(title = 'API Schema', description = 'API documentation'), name = 'api_schema'),<br>
![5](https://github.com/bounswe/bounswe2023group4/assets/52269552/ab82dd14-897d-41d9-8d8e-1c9049d9a246)<br>
#### **Check the documentation after running the server**
Use the link http://127.0.0.1:8000/api/api_schema<br>
![7](https://github.com/bounswe/bounswe2023group4/assets/52269552/518265b0-852f-422b-9a05-b23642846f29)<br>
#### **Install Swagger using the command**
pip install django-rest-swagger<br>
![6](https://github.com/bounswe/bounswe2023group4/assets/52269552/ced039bc-4216-4b3e-a877-9ca53b1365ab)<br>
#### **Go to the settings.py file**
In the TEMPLATES list, insert the following line into DIR os.path.join(BASE_DIR, 'templates')<br>
![8](https://github.com/bounswe/bounswe2023group4/assets/52269552/c8d65fc1-c895-4e0b-9640-05d424bfdb35)<br>
#### **Under the API directory, create a new folder. Call it templates**
#### **In the templates folder, create the file docs.html**
![11](https://github.com/bounswe/bounswe2023group4/assets/52269552/29ce2fa9-aefb-4ae6-947f-6e424e3e404e)<br>
#### **Copy the code in the [link ](https://gist.github.com/dotja/6da4783e3f1f1e1dd569a116660e9c42)"Check the third step."**
#### **Back to the URL.py, add the following lines in urlpatterns**
from django.views.generic import TemplateView<br>
 path('docs/', TemplateView.as_view( template_name='docs.html', extra_context={'schema_url':'api_schema'}), name='swagger-ui'),<br>
![11](https://github.com/bounswe/bounswe2023group4/assets/52269552/5371c614-4b3a-4ed4-bec2-c180072b9d89)<br>
#### **Check the documentation after running the server**
Use the link http://127.0.0.1:8000/api/docs/<br>
![12](https://github.com/bounswe/bounswe2023group4/assets/52269552/b0ed112b-16ab-4ae6-9139-f6d9b4421115)<br>
## References and additional resources:
Please refer to this [video](https://www.youtube.com/watch?v=JC6gHKeegk4&ab_channel=Djangoroad) and this [repo](https://gist.github.com/dotja/6da4783e3f1f1e1dd569a116660e9c42) if you have additional questions. They were immensely helpful in preparing the guide. 
