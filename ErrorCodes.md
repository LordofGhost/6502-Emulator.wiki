# W65C02 (CPU) 1000-1999

## 1000-1199: Allgemeine CPU-Fehler

## 1200-1399: Register-Fehler

### 1200
Type: Critical
Description: Cannot write to RAM, because RW is set to read.

## 1400-1599: Befehlssatz-Fehler

### 1400
Type: Critical
Description: Op code does not exist.

## 1600-1799: Interrupt- und Timing-Fehler

# RAM (e_RAM): 2000-2999

## 2000-2199: Speicherzugriffsfehler

### 2000
Type: Critical
Description: Cannot write to RAM, because RW is set to read.

## 2200-2399: Adressierungsfehler

### 2200
Type: Critical
Description: Address not inside RAM, higher than 0x4000. While trying to read from RAM.

### 2201
Type: Critical
Description: Address not inside RAM, higher than 0x4000. While trying to write to RAM.

## 2400-2599: Initialisierungsfehler

## 2600-2799: Datenintegritäts- und kritische RAM-Fehler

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

# I/O (e_IO): 4000-4999

## 4000-4199: Kommunikationsfehler

## 4200-4399: Protokollfehler

## 4400-4599: Gerätefehler

## 4600-4799: Initialisierungs- und kritische I/O-Fehler