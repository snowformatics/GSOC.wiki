# About BluVision

Deep investigation of the intimate details of the plant-pathogen interactions is essential to truly understand the defense mechanism of the plants and the evading strategies of the pathogens. By using this knowledge in plant breeding we may significantly diminish the enormous disease-related losses in agriculture by simultaneous reduction of application of potentially hazardous pesticides. We have developed the BluVision image analysis Framework for studying plant-pathogen interactions on micro- and macroscopic level. The system is build to cover the complete life cycle (Figure 2) of the important barley and wheat pathogen powdery mildew (Blumeria graminis, Figure 1) by collecting and analyzing image data from three key developmental stages but can be applied also to other plant-pathogen interactions.

<img src="https://github.com/snowformatics/GSOC/blob/master/Slide1.png" width="70%" height="70%"><br>
### Figure 1: Blumeria graminis on barley plants

<img src="https://github.com/snowformatics/GSOC/blob/master/Bild3.png" width="70%" height="70%"><br>
### Figure 2: Blumeria graminis life cycle

# About our organization
The IPK is one of the world's leading international institutions in the field of plant genetics and crop science. Its research program and services contribute materially to conserving, exploring and exploiting crop diversity. Its research goals are driven by the need to ensure an efficient and sustainable supply of food, energy and raw materials, thereby addressing a major global ecological challenge.

# What software we create?
BluVision is a software and hardware framework for high-throughput image acquisition and analysis of microscopic and macroscopic images in plant pathology (Figure 3). The microscopic module is based on a state of the art high-throughput microscope scanner (Zeiss Axio Scan.Z1) (Figure 4). The macroscopic module is based on a custom fully automated multispectral 2D imaging station (Figure 5).

<img src="https://github.com/snowformatics/GSOC/blob/master/Slide4.PNG" width="90%" height="90%"><br>
### Figure 3: BluVision Framework

<img src="https://github.com/snowformatics/GSOC/blob/master/Bild9.png" width="70%" height="70%"><br>
### Figure 4: BluVision Micro Module

<img src="https://github.com/snowformatics/GSOC/blob/master/Bild8.png" width="70%" height="70%"><br>
### Figure 5: BluVision Macro Module


Our image analysis pipeline is aimed to detect and analyze microscopic infection events (Figure 6) and macroscopic disease symptoms (Figure 7). 

<img src="https://github.com/snowformatics/GSOC/blob/master/Bild11.png" width="70%" height="70%"><br>
### Figure 6: Blumeria graminis hyphae segmentation and prediction

<img src="https://github.com/snowformatics/GSOC/blob/master/Bild10.png" width="70%" height="70%"><br>
### Figure 7: Blumeria graminis prediction on barley leafs

 Whereas some modules of the framework run already as advanced prototypes, some other parts still need developers input.

![BluVision Modules](https://github.com/snowformatics/GSOC/blob/master/Bild7.png?raw=true)
 
# Why is it interesting?
Novel tools and technologies enabled wide use of high-throughput microscopy image analysis in several fields of medicine and life sciences but the available software applications are still very limited. Software developers with expertise in this area are expected to be highly demanded in the future.
 
# Who uses it?
As any project still in development, the use of the software is limited but we have used it successfully in several scientific projects in the area of plant pathology. By adding more features, and most importantly a GUI, we will increase the functionality of the software and will make it accessible to a broader group of potential users in plant pathology and beyond.  


# What languages is it written in?
BluVision is written in Python 3.
 
# How is it going to change the world?
Crop protection is mostly provided by the application of chemical agents, which can be harmful to the environment while a more sustainable disease control is resistance breeding. The plant breeding is as old as the domestication of the first agricultural plants (>10 000 years). The “Green revolution” of the 1950-1960 or the more recent genomics revolution introduced many new approaches and technologies but the observation methods of the breeders remained mostly unchanged. Typically, a breeder will look on the appearance (phenotype) of the plant and will select for plants that carry favorable traits, such as higher grain yield or stronger resistance to diseases. Introducing of the so-called molecular markers was the first significant improvement to boost dramatically breeding research. Recently, new observation methods for so-called phenotyping were introduced, thus providing the fundament for another breeding revolution. However, phenotyping of the microscopic early, and most critical stages of the interactions between plants and pathogens, was significantly embarrassed by a lack of technology for high-throughput automated microscopy. To meet this challenge, we have developed the “BluVision” Framework aimed to allow strictly quantitative assessment of disease and host responses on macroscopic and microscopic level.
The platform is using different types of image acquisition hardware (micro- and macro imaging) and image analysis techniques (pixel- and object-based). However, the complexity of certain image analysis tasks requires more sophisticated approaches as Deep learning/CNNs.

