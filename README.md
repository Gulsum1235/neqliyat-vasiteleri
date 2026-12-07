using System;
using System.Collections.Generic;

class Vehicle
{
    public string Brand;
    public int Speed;

    public virtual void MakeSound()
    {
        Console.WriteLine("Nəqliyyat vasitəsinin səsi.");
    }
}

class Car : Vehicle
{
    public override void MakeSound()
    {
        Console.WriteLine(Brand + ": BİP BİP!");
    }
}

class Motorcycle : Vehicle
{
    public override void MakeSound()
    {
        Console.WriteLine(Brand + ": BRUM BRUM!");
    }
}

class Bicycle : Vehicle
{
    public override void MakeSound()
    {
        Console.WriteLine(Brand + ": Zəng səsi!");
    }
}

class Program
{
    static void Main()
    {
        List<Vehicle> vehicles = new List<Vehicle>()
        {
            new Car { Brand = "BMW", Speed = 180 },
            new Motorcycle { Brand = "Yamaha", Speed = 120 },
            new Bicycle { Brand = "Giant", Speed = 30 }
        };

        foreach (Vehicle vehicle in vehicles)
        {
            vehicle.MakeSound();
        }
    }
}
