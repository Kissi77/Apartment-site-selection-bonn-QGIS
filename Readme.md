# Apartment Location Suitability Analysis – Bonn (QGIS)

## **Overview**
This project demonstrates a practical GIS-based site selection workflow using QGIS.  
The objective is to identify suitable apartment locations in the city of Bonn based on
environmental constraints, accessibility requirements, and preferred urban districts.

The analysis reflects real-world GIS tasks such as spatial data preparation, quality
assurance, spatial querying, and cartographic output.

---

## **Requirements & Criteria**

### **Noise Avoidance**
- Minimum distance of **500 meters from motorways**

### **Accessibility**
- Within **3 km of the workplace**, **OR**
- Within **1 km of a railway station**

### **Preferred Districts**
- Endenich  
- Bonn-Zentrum  
- Südstadt  
- Poppelsdorf  
- Kessenich  
- Dottendorf  
- Villenviertel  
- Alt-Godesberg  

---

## **Methodology**
- Prepared and validated vector datasets (motorways, railway stations, districts, workplace)
- Created buffer zones for motorways, workplace, and railway stations
- Applied spatial and attribute queries to filter valid areas
- Combined all constraints using spatial intersection to generate the final suitability layer
- Performed geometry and attribute checks to ensure data completeness and consistency

---

## **Outputs**
- GIS layer containing all valid apartment locations
- Cartographically complete map exported as PDF, including:
  - Title
  - Legend
  - North arrow
  - Scale bar

---

## **Tools & Technologies**
- **QGIS**
- Vector data processing
- Spatial queries and buffer analysis
- Cartographic map design (Print Layout)

---

## **Use Case**
This workflow is transferable to infrastructure and utility-related GIS tasks such as:
- Location suitability and constraint analysis
- Infrastructure and network corridor planning
- GIS data quality assurance and documentation
- Map creation for internal decision-making

