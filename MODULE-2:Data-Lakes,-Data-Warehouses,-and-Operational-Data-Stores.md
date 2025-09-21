Data Lakes:
Unstructured Data's Haven: Data lakes act as vast reservoirs of raw, unstructured data, capturing everything from logs and XML files to social media posts. They offer unparalleled flexibility in data storage, allowing businesses to store data in its native format without the need for upfront schema definition. This flexibility makes data lakes an ideal solution for storing large volumes of diverse data, enabling advanced analytics and machine learning models that can drive significant insights and innovation. 


Data Warehouse: 
Structured for Analysis: In contrast, data warehouses are highly structured repositories designed to facilitate efficient data analysis and reporting. They resemble a well-organised email system with sub-inboxes and labels, where data is categorised and stored in a manner that makes it easily accessible for specific queries and reports. This structured environment supports complex queries, business intelligence, and data mining efforts, enabling organisations to derive actionable insights from their accumulated data. Data warehouses are essential for businesses that rely on historical data analysis to inform strategic decisions, offering a stable and reliable platform for data storage and retrieval.

Operational Data Stores (ODS):

Real-Time Data Processing: Operational data stores are designed for the real-time processing of transactional data, supporting day-to-day business operations. They enable the immediate availability of operational data for analysis and decision-making, acting as a bridge between transactional databases and data warehouses or data lakes.

**TODO LIST****

Consider a specific business scenario or project within your organisation where the choice between a data lake, 
data warehouse, and ODS would be critical. 

Discuss your thoughts in your learning journal, and identify a stakeholder who could offer additional perspective on this decision.



===========================================================================================================================================
MODULE 2:Intro to Data Structuring: Schema-on-Write, Relational Modelling

SCHEME-0N-WRITE : 
Schema-on-write is a foundational concept in data management, particularly relevant to relational databases. It requires that the schema, or structure of the data, be defined before any data is written to the database. 
This pre-definition ensures data consistency and integrity, as each data entry must conform to the established schema, including data types, relationships, and constraints. This approach is akin to planning the architecture of a building before construction begins, ensuring that all components fit together as intended and meet specific standards.


Schema on Write | Schema on Read:

Fast reads      | Slower reads
Slower loads    | Fast loads
Not agile       | Very agile
Structured      | Structured / Unstructured
Fewer errors    | More errors

RELATIONAL MODEDELLING : 
Relational modelling is a method used to structure data in a database by defining relationships among data points. 
It involves organising data into tables (relations) that include rows (records) and columns (attributes). 
Key concepts such as primary keys (unique identifiers for each record) and foreign keys (identifiers that establish relationships between tables) are crucial. Relational models facilitate efficient data retrieval and manipulation through structured queries. This methodical approach to organising data is similar to creating a detailed map of a city, where every element has a specific place and relation to others, enabling easy navigation and management


***TODO LIST****
Reflect on the data currently managed within your organisation. How many relational databases can you identify?

Investigate a specific example where restructuring data according to relational modelling principles enhanced operational efficiency or decision-making.

Write down your analysis in your learning journal, including the current challenges, proposed improvements, and the expected benefits.

Identify a colleague or a stakeholder in your business who could provide insights into how these changes might be implemented.



Storing Data On-Premise vs. In the Cloud:

ON-PREMISE: 
On-premise storage involves maintaining data servers and infrastructure within an organisation's physical premises. This traditional method offers complete control over the data environment, including security protocols and access mechanisms. It is akin to keeping valuable documents in a safe within one's own house, where access and security can be directly managed. However, this comes with the responsibility of managing hardware, software, and ensuring data protection, which can be costly and resource-intensive. On-premise storage is best suited for organisations with high-security requirements or those that handle sensitive data, where regulatory compliance and data sovereignty are paramount.

ON CLOUD: 
Cloud storage represents the shift towards hosting data on servers managed by third-party providers, accessible over the internet. This model offers flexibility, scalability, and cost-efficiency, as organisations can easily adjust their storage needs and only pay for the capacity they use. The cloud storage model can be compared to renting a safe deposit box in a bank; while it's off-site and managed by another entity, it promises security, accessibility, and scalability. However, it also involves trusting a third party with the data and potentially facing issues related to data transfer speeds and internet dependency. Cloud storage is ideal for organisations looking for operational flexibility, cost savings on hardware, and the ability to scale quickly.
h
HYBRID: 
Cloud storage represents the shift towards hosting data on servers managed by third-party providers, accessible over the internet. This model offers flexibility, scalability, and cost-efficiency, as organsations can easily adjust their storage needs and only pay for the capacity they use. The cloud storage model can be compared to renting a safe deposit box in a bank; while it's off-site and managed by another entity, it promises security, accessibility, and scalability. However, it also involves trusting a third party with the data and potentially facing issues related to data transfer speeds and internet dependency. Cloud storage is ideal for organisations looking for operational flexibility, cost savings on hardware, and the ability to scale quickly.