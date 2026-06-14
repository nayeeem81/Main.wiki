## Redesign for best practices

### Banner Carousal (1 image or 4 images) two template

1. HTML (for Desktop Banner Carousal)
2. JS code for the carousal.

### Details:
1. Template (partial views): _BannerCarousel.cshtml (4) & _Banner.cshtml (1 fixed)
2. It is provided with a model: PagePanelViewModel 
3. Model properties are:
 - PageID
 - PanelID
 - PanelTemplate 
 -- EnumPanelTemplate: AdminBannerCarousel, 
 -- Description: Admin: Banner Carousel: 4 Ad Spaces
**Definition: User is the admin user. He/she will post 4 ads with one image each. Or in one ad, admin can upload 4 images. He/she can add up to 4 images from one ad or multiple ads to complete the template retirement.** 
 - List of PanelPostViewModel (List<PanelPostViewModel>) for Images 
 -- PanelPostID
 -- EnumPostType (Ad or Product)
 -- ImageOrderID
 -- ImageFileID
 -- ImageFileContent (byte []?)

### Code Logic:

### HTML:
In the carousal template in a loop the images and their related (id, fie content) are placed.

### Java Script:
1. The code will do the work of the carousal implementation.
2. Plan is to use plain Vanila java script for the carousal.

## Conclusion:
This is a dynamic image (from database) based banner carousal. This primary use is in the home page. User can place the template panel anywhere in any page.

## Fine Tune (Light Weight)

### Web Project:
1. PagePanelViewModel: This model needs to cleanup with only needed properties. This view model is used for configuring where some properties are for dropdown, id and display property. We need to create another View Model with only needed properties. (PanelDisplayViewModel)
2. PanelPostViewModel: This model also needs to clean for display for the carousal only. Need to create a new model only for display in view. (PostDisplayViewModel) 

### Service Layer:
1. PagePanelDataModel: This is used to map to entity as (Data Transfer Object). For query to display, we will create a new model (DTO). Mapping will happen in the service layer. Web Project will get a lightweight data object to map.
2. New Models: PanelDisplayDataModel, PostDisplayDataModel

### Reuse of Models:
1. All the Ad panels are designed with PanelDisplayViewModel and PostDisplayViewModel.
2. Only differences are the number of posts and the type of templates. 
3. Same goes to Product based templates. Same these two models are used for each type of templates. (With extra fields: CategoryID and SubCategoryID). When the product related templates are designed, they are saved in same table. We just know the post by PostType (Product or Ad).
4. Reuse in the Product Details Page