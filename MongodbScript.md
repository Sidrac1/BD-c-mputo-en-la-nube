// Trash & Track
//script con estructura para mongoDB

use TrashNTrack
db.createCollection("Tipo I");
db.createCollection("Tipo II");
db.createCollection("Tipo III");


//Esta inserción de datos es solamente un ejemplo de los datos registrados en la BD, los datos fueron realizados por medio de un simulador que alterna entre el IdEmpresa y con variación en los datos. Consulte el archivo Simulator.js para ver la lógica de las inserciones de forma dinámica.

db["Tipo I"].insertOne({
  "IdEmpresa": 25,
  "Name": "Tipo I",
  "Descripcion": "Tuvanosa 1",
  "Status": "active",
  "Type": 1,
  "MaxWeight_kg": 150,
  "Values": {
    "Temperature_C": 26.34,
    "Humidity_RH": 70.02,
    "Air_Quality_Ppm": 398.41,
    "Gas_Ppm": 5.63,
    "Distance_Cm": 2.74,
    "Weight_Kg": 90,
    "Is_Open": "true",
    "Open_Count": 5
  }
});