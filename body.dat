import math

class BMI:

  def __init__(self, filename):

    #create a dictionary to hold the index of each variable
    self.indexes = {"bitrochantericDiameter":2, "chestDepth":3, "chestDiameter":4, "ankleGirth":19, "wristGirth":20, "age": 21, "weight":22, "height":23}

    #create lists to hold the data
    self.BMIfile = filename
    self.age_list = []
    self.weight_list = []
    self.height_list = []
    self.chestDiameter = []
    self.chestDepth = []
    self.bitrochantericDiameter = []
    self.wristGirth = []
    self.ankleGirth = []
    
    self.oldBMIlist = []
    self.newBMIlist = []

    #call the methods
    self.processFile()
    self.oldBMI()
    self.newBMI()
    lin = linearRegression()
    slope1, corr1, intercept1 = lin.calculate_sums(self.weight_list, self.newBMIlist)
    slope2, corr2, intercept2 = lin.calculate_sums(self.age_list, self.oldBMIlist)

    #output the results
    print("Slope1: ", slope1)
    print("Correlation1: ", corr1)
    print("Intercept1: ", intercept1)

    print("Slope2: ", slope2)
    print("Correlation2: ", corr2)
    print("Intercept2: ", intercept2)

    
  def processFile(self):
    #open the file and read the data
    file = open(self.BMIfile, "r")
    read_file = file.read()
    lines = read_file.split("\n")
    
    for human_line in lines:
      human_data = human_line.split()
      age = float(human_data[self.indexes["age"]])
      weight = float(human_data[self.indexes["weight"]])
      height = float(human_data[self.indexes["height"]])
      chestDiameter = float(human_data[self.indexes["chestDiameter"]])
      chestDepth = float(human_data[self.indexes["chestDepth"]])
      bitrochantericDiameter = float(human_data[self.indexes["bitrochantericDiameter"]])
      wristGirth = float(human_data[self.indexes["wristGirth"]])
      ankleGirth = float(human_data[self.indexes["ankleGirth"]])

      #append the data to the appropriate list
      self.age_list.append(age)
      self.weight_list.append(weight)
      self.height_list.append(height)
      self.chestDiameter.append(chestDiameter)
      self.chestDepth.append(chestDepth)
      self.bitrochantericDiameter.append(bitrochantericDiameter)
      self.wristGirth.append(wristGirth)
      self.ankleGirth.append(ankleGirth)

  #calculate the old BMI
  def oldBMI(self):

    index = 0
  
    for weight in self.weight_list:
      weight = self.weight_list[index]
      height = self.height_list[index]
      oldBMI = weight / height ** 2
      self.oldBMIlist.append(oldBMI)

      index += 1

  #calculate the new BMI
  def newBMI(self):
    
    index = 0
    
    for height in self.height_list:
      chestDiameter = self.chestDiameter[index]
      chestDepth = self.chestDepth[index]
      bitrochantericDiameter = self.bitrochantericDiameter[index]
      wristGirth = self.wristGirth[index]
      ankleGirth = self.ankleGirth[index]

      index += 1
    
      new_BMI = -110 + 1.34*chestDiameter + 1.54*chestDepth + 1.2 * bitrochantericDiameter + 1.11* wristGirth + 1.15*ankleGirth + 0.177*height
      self.newBMIlist.append(new_BMI)
    

class linearRegression:


  def calculate_sums(self, xlist, ylist):
    
    sumX = sum(xlist)
    sumY = sum(ylist)
    sumXY = 0
    sumX2 = 0
    sumY2 = 0
    N = 0

    index = 0

    
    for x in xlist:
      sumXY += xlist[index]*ylist[index]
      sumX2 += xlist[index]**2
      sumY2 += ylist[index]**2
      N += 1
      index += 1

    slope, corr = self.slope_correlation(sumX, sumY, sumXY, sumX2, sumY2, N)
    intercept = self.intercept(sumX, sumY, slope, N)

    return slope, corr, intercept

  #calculate the slope and correlation
  def slope_correlation(self, sumX, sumY, sumXY, sumX2, sumY2, N):
    
    slope = (N*sumXY - (sumX*sumY)) / (N*sumX2 - (sumX**2))
    corr = (N*sumXY - (sumX*sumY)) / math.sqrt((N*sumX2 - (sumX**2)) * (N*sumY2 - (sumY**2))) 

    return slope, corr

  #calculate the intercept
  def intercept(self, sumX, sumY, slope, N):
    # y = mx + b
    intercept = (sumY - (slope*sumX)) / N
    
    return intercept

#main function to run the program and create an instance of the BMI class
def main():
  b = BMI("body.dat")

main()