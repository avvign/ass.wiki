//AccountTester.java


package com.capgemini.trg.ui;
import com.capgemini.trg.service.Account;
import com.capgemini.trg.service.PersonInheritance;

public class AccountTester {

	public static void main(String args[]){
		PersonInheritance person=new PersonInheritance(26,"Smith");
		PersonInheritance person1=new PersonInheritance(26,"Kathy");
		 Account account = new Account((long)(Math.random()*100000),3000.0,person);
		 Account account1=new Account((long)(Math.random()*100000),3000.0,person1);
		 System.out.println("Account Details of smith: "+account);
		 System.out.println();
		 System.out.println("Account Details of kathy: "+account1);
		 System.out.println();
		 account.deposit(2000.00);
		 System.out.println("after Rs.2000.0 deposit into smith account");
		 System.out.println(account);
		 System.out.println();
		 System.out.println("after withdrawing rs.2000.0 from kathy account:");
		 account1.withdraw(2000.0);
		 System.out.println(account1); 
	}
}
