package assignmentSele;

import java.time.Duration;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.support.ui.ExpectedConditions;
import org.openqa.selenium.support.ui.WebDriverWait;

public class Assign7 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub

	    WebDriver driver = new ChromeDriver();

        driver.manage().window().maximize();
        driver.get("http://uitestingplayground.com/autowait");
       
        driver.findElement(By.xpath("//button[text()='Apply 5s']")).click();
       
        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        wait.until(ExpectedConditions.elementToBeClickable(By.id("target")));
        driver.findElement(By.id("target")).click();

        System.out.println("Blue button clicked successfully");

        driver.quit();
		
	}

}
