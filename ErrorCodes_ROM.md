# ROM (e_ROM): 3000-3999

## 3000-3199: Ladefehler
This errors can only happen during ROM initialisierung

### 3000
Type: Critical
Description: Either the file does not exist or a folder has been specified as the path.

### 3001
Type: Critical
Description: File size does not match ROM size. The size of the input file needs be exactly 32768 bytes.

### 3002
Type: Critical
Description: Input file could not be loaded. 

### 3003
Type: Critical
Description:  Error while reading the file. A possible problem is that the file is smaller than 32768 bytes.

## 3200-3399: Schreibschutzfehler

## 3400-3599: Adressierungsfehler

### 3400
Type: Critical
Description: Address not inside ROM, lower than 0x8000.

### 3401
Type: Critical
Description: Address not inside ROM, higher than 0xFFFF.

## 3600-3799: Datenkorruptions- und kritische ROM-Fehler