# selenium-tasksfrom selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.chrome.options import Options
import time
# Initialize the Chrome driver
driver = webdriver.Chrome()

# Step 1: Open the webpage
driver.get("https://www.guvi.in/")
time.sleep(3)
#self
text_msg = driver.find_element(By.XPATH,value ="//*[@id='solutionslink']").text
print(text_msg )
#parent
parent = driver.find_element(By.XPATH, value="//*[@id='solutionslink']/parent::*")
print("Parent Tag Name:", parent.tag_name)

ancestors = driver.find_elements(By.XPATH,value="//*[@id='solutionslink']/ancestor::*")
print(len(ancestors ))

# Locate all following siblings
following_siblings = driver.find_elements(By.XPATH, value="//*[@id='solutionslink']/following-sibling::*")
print("Number of following siblings:", len(following_siblings))

# Select all preceding elements
preceding_elements = driver.find_elements(By.XPATH, value= "//*[@id='solutionslink']/preceding::*")
print("Number of preceding elements:", len(preceding_elements))

time.sleep(3)
driver.quit()
