# Estructura del bucket S3 : s3-objetos-proyecto

| Identificador Proyecto  | Número Hito | Nombre documento          |
|-------------------------|-------------|---------------------------|
|       1    			  |     1       | Kingdom Town for Gods.pdf	

**Clave del documento S3**: "/1/1/Kingdom Town for Gods.pdf"



# Estructura de la tabla de DynamoDb: ddb-hitos-proyecto

| Campo            | Tipo DynamoDB       | Ejemplo de valor                                                         |
|------------------|---------------------|--------------------------------------------------------------------------|
| id_proyecto      | Number              | 1                                                                        |
| numero_hito      | Number              | 2                                                                        |
| fecha_hito       | String (S)          | "2025-06-01T18:30:22Z"                                                   |
| fecha_envio      | String (S)          | "2025-06-01T18:30:22Z"                                                   |
| alumno_envio     | Number              | 5                                                                        | 
| clave_documento  | String (S)          | "/1/1/Kingdom Town for Gods.pdf"      |
| resumen_entrega  | String (S)          | "En este hito se ha añadido el índice..."                                |
| estado           | String (S)          | "Enviado"                                                                |
