//Account.java

package com.capgemini.trg.service;

public class Account extends PersonInheritance {
	private Long accNum;
	private Double balance;
	private PersonInheritance accHolder;
	public Account() {
		super();

	}
	public Account(Long accNum, Double balance, PersonInheritance accHolder) {
		super();
		this.accNum = accNum;
		this.balance = balance;
		this.accHolder = accHolder;
	}
	public Long accNumAutoGeneration(){
		this.accNum+=1000L;
		return this.accNum;
	}

	public Long getAccNum() {
		return accNum;
	}

		public void setAccNum(Long accNum) {
		this.accNum = accNum;
	}

		public Double getBalance() {
		return balance;
	}

		public void setBalance(Double balance) {
		this.balance = balance;
	}

		public PersonInheritance getAccHolder() {
		return accHolder;
	}

		public void setAccHolder(PersonInheritance accHolder) {
		this.accHolder = accHolder;
	}

	public void deposit(Double amount){
		this.balance=this.balance+amount;
	}

	public double withdraw(Double amount){
		if(this.getBalance()<=0.0){
			System.out.println("No balance in your Current Account");
			return -1.0;
		}else if(this.getBalance()<amount){
			System.out.println("Insufficient funds in your Current Account");
			return 0.0;
		}else if((this.getBalance()-amount)<500.00){
			System.out.println("Minimum balance of Rs.500 should be maintained in your current Account");
			
		}
		this.setBalance(this.getBalance()-amount);
		return amount;
	}
		
	@Override
	public String toString() {
		return "Account [accNum=" + accNum + ", balance=" + balance
				+ ", accHolder=" + accHolder + "]";
	}

}
