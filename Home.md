# Report
# Homework 1
# Group 6
# (Rumit Singh Tuteja, Swati Jha and Sakshi Shrivastava)
 
### DB schema: 

### The DB schema that we have designed includes 4 tables. 3 tables namely grocery, lifestyle, and produce are to store the products with their discount and price details. The 4th table is used to map the uuid with the tables of their corresponding region. 

### Following is the coding sample:

### var regionSchema = new Schema({
###   majorminor: {type:String,required:true},
###   category:{type:String,unique:true,required:true}
### }, {collection:'region'});

### var grocerySchema = new Schema({
###   discount: {type:String},
###   name:{type:String},
###   photo: {type:String},
###   price:{type:Number},
###   region:{type:String}
### }, {collection:'grocery'});
### var lifestyleSchema = new Schema({
###   discount: {type:String},
###   name:{type:String},
###   photo: {type:String},
###   price:{type:Number},
###   region:{type:String}
### }, {collection:'lifestyle'});
### var produceSchema = new Schema({
###   discount: {type:String},
###   name:{type:String},
###   photo: {type:String},
###   price:{type:Number},
###   region:{type:String}
### }, {collection:'produce'});

### API Description: 

### We created two services, both get services, to return the data. 

### getProducts/:id: this API passes the major and minor of the beacon as a parameter and returns the data for corresponding region in response.
### getAllProducts: This API is called when no beacon is detected in the region and returns data corresponding to all regions in response.

### Algorithm description:

### To avoid the oscillation when the user approaches a spot where two beacons are at the same proximity we tried few algorithms and methods but none of them worked for us. At last we added a scan period of 3 seconds for the beacon manager to add a delay in scanning for the beacons. This method seemed to have worked the best for us. 

### 1. We have set the scan period for 3 seconds so that we avoid oscillation every one second.
### 2. For every scan we are calculating the distance for every signal and storing the result in the map with key as majorid+minor id and value as distance. 
### Distance is calculated based on the below formula.

### private double getDistance(int measuredPower, int rssi) {
###   return Math.pow(10d, ((double) measuredPower - rssi) / (10 * 2));
### }
### So for every scan we check the new distance with the old one and only if it is greater than 3 we are updating the list.
