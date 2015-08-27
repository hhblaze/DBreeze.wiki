In this guide we will create customers, orders for customers and search those orders.

Create WinForm application.
Add NuGet reference to protobuf-net and DBreeze from Nuget.
On the form create a button.

Here is the code of the form.

```C#
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

using DBreeze;
using DBreeze.Utils;

namespace DBreezeQuickStart
{


    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        public static DBreeze.DBreezeEngine engine = null;

        protected override void OnFormClosing(FormClosingEventArgs e)
        {
            base.OnFormClosing(e);

            if (engine != null)
                engine.Dispose();
        }       

        void InitDb()
        {
            if (engine == null)
            {
                engine = new DBreezeEngine(new DBreezeConfiguration { DBreezeDataFolderName = @"D:\temp\DBreezeTest\DBR1" });                

                //Setting default serializer for Protobuf
                DBreeze.Utils.CustomSerializator.ByteArraySerializator = ProtobufSerializer.SerializeProtobuf;
                DBreeze.Utils.CustomSerializator.ByteArrayDeSerializator = ProtobufSerializer.DeserializeProtobuf;
            }
        }

        /// <summary>
        /// --------------------------------------    START TEST HERE   -------------------------------------
        /// </summary>
        /// <param name="sender"></param>
        /// <param name="e"></param>
        private void button1_Click(object sender, EventArgs e)
        {
            //One time db init
            this.InitDb();

            //Simple test

            ////Test insert
            //using (var tran = engine.GetTransaction())
            //{
            //    tran.Insert<int, int>("t1", 1, 1);
            //    tran.Insert<int, int>("t1", 1, 2);
            //    tran.Commit();
            //}

            ////Test select
            //using (var tran = engine.GetTransaction())
            //{
            //    foreach (var row in tran.SelectForward<int, int>("t1"))
            //    {
            //        Console.WriteLine(row.Value);
            //    }
            //}


            //More complex test

            //!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!  RUN ONLY ONCE, THEN CLEAR DB

            Order order = null;

            //Inserting CustomerId 1
            var customer = new Customer() { Name = "Tino Zanner" };
            Test_InsertCustomer(customer);

            //Inserting orders for customer 1
            for (int i = 0; i < 5; i++)
            {
                order = new Order { CustomerId = customer.Id, udtCreated = DateTime.UtcNow };
                Test_InsertOrder(order);
            }

            //Inserting CustomerId 2
            customer = new Customer() { Name = "Michael Hinze" };
            Test_InsertCustomer(customer);

            //Inserting orders for customer 2
            for (int i = 0; i < 8; i++)
            {
                order = new Order { CustomerId = customer.Id, udtCreated = DateTime.UtcNow };
                Test_InsertOrder(order);
            }

            //Getting all orders
            Console.WriteLine("All orders");
            Test_GetOrdersByDateTime(DateTime.MinValue, DateTime.MaxValue);

            //Getting Orders of customer 1
            Console.WriteLine("Orders of customer 1");
            Test_GetOrdersByCustomerIdAndDateTime(1,DateTime.MinValue, DateTime.MaxValue);

            //Getting Orders of customer 2
            Console.WriteLine("Orders of customer 2");
            Test_GetOrdersByCustomerIdAndDateTime(2, DateTime.MinValue, DateTime.MaxValue);

            /*
            Result: 
            Inserted CustomerId: 1, Name: Tino Zanner
            Inserted CustomerId: 2, Name: Michael Hinze
            All orders
            27.08.2015 15:51:56.773 orderId: 1
            27.08.2015 15:51:56.797 orderId: 2
            27.08.2015 15:51:56.808 orderId: 3
            27.08.2015 15:51:56.818 orderId: 4
            27.08.2015 15:51:56.828 orderId: 5
            27.08.2015 15:51:56.846 orderId: 6
            27.08.2015 15:51:56.856 orderId: 7
            27.08.2015 15:51:56.866 orderId: 8
            27.08.2015 15:51:56.875 orderId: 9
            27.08.2015 15:51:56.911 orderId: 10
            27.08.2015 15:51:56.920 orderId: 11
            27.08.2015 15:51:56.929 orderId: 12
            27.08.2015 15:51:56.938 orderId: 13
            Orders of customer 1
            27.08.2015 15:51:56.773 orderId: 1
            27.08.2015 15:51:56.797 orderId: 2
            27.08.2015 15:51:56.808 orderId: 3
            27.08.2015 15:51:56.818 orderId: 4
            27.08.2015 15:51:56.828 orderId: 5
            Orders of customer 2
            27.08.2015 15:51:56.846 orderId: 6
            27.08.2015 15:51:56.856 orderId: 7
            27.08.2015 15:51:56.866 orderId: 8
            27.08.2015 15:51:56.875 orderId: 9
            27.08.2015 15:51:56.911 orderId: 10
            27.08.2015 15:51:56.920 orderId: 11
            27.08.2015 15:51:56.929 orderId: 12
            27.08.2015 15:51:56.938 orderId: 13
            */
            return;


          
        }

        [ProtoBuf.ProtoContract]
        public class Customer
        {
            [ProtoBuf.ProtoMember(1, IsRequired = true)]
            public long Id { get; set; }

            [ProtoBuf.ProtoMember(2, IsRequired = true)]
            public string Name { get; set; }
        }

        [ProtoBuf.ProtoContract]
        public class Order
        {
            [ProtoBuf.ProtoMember(1, IsRequired = true)]
            public long Id { get; set; }

            [ProtoBuf.ProtoMember(2, IsRequired = true)]
            public long CustomerId { get; set; }

            /// <summary>
            /// Order datetime creation
            /// </summary>
            [ProtoBuf.ProtoMember(3, IsRequired = true)]
            public DateTime udtCreated { get; set; }            
        }

        /// <summary>
        /// 
        /// </summary>
        /// <param name="cust"></param>
        void Test_InsertCustomer(Customer cust)
        {
            try
            {
                using (var tran = engine.GetTransaction())
                {
                    //In table Customers under index 1 we will have nested table with customers
                    var tbl = tran.InsertTable<int>("Customers", 1, 0);
                    //Under index 2 we will have monotonically grown id

                    if (cust.Id < 1)
                    {
                        //Insert, getting new ID
                        cust.Id = tran.Select<int, long>("Customers", 2).Value + 1;
                        //and inserting id back into index 2
                        tran.Insert<int, long>("Customers", 2, cust.Id);
                    }

                    //Inserting or updating customer
                    tbl.Insert<long, Customer>(cust.Id, cust);

                    //Committing entry
                    tran.Commit();
                }

                using (var tran = engine.GetTransaction())
                {
                    //Checking if customer is saved
                    var tbl = tran.SelectTable<int>("Customers", 1, 0);
                    var row = tbl.Select<long, Customer>(cust.Id);
                    if (row.Exists)
                        Console.WriteLine("Inserted CustomerId: {0}, Name: {1}", row.Value.Id, row.Value.Name);
                    else
                        Console.WriteLine("Insert failed");
                }
            }
            catch (Exception)
            {

                throw;
            }
           
        }

        /// <summary>
        /// 
        /// </summary>
        /// <param name="order"></param>
        void Test_InsertOrder(Order order)
        {
            try
            {
                /*
                In our case, we will store orders of all customers in one table Orders.
                Of course we could create for every customer his own Table, like Order1, Order2...etc

                Later we will want to search orders:
                    1. by ID
                    2. by DateTime From-To
                    3. by CustomerId and DateTime From-To

                    To fulfill 2 and 3 we will need several extra indexes.

                */                
                using (var tran = engine.GetTransaction())
                {
                    var tbl = tran.InsertTable<int>("Orders", 1, 0);
                    //Under index 2 we will have monotonically grown id

                    //Index for search type 2
                    var tblDateIndex = tran.InsertTable<int>("Orders", 3, 0);
                    //Index for for search type 3
                    var tblCustomerAndDateIndex = tran.InsertTable<int>("Orders", 4, 0);

                    byte[] key = null;

                    if (order.Id < 1)
                    {
                        //Under index 2 we will store counter for unique orders id
                        //Insert, getting new ID
                        order.Id = tran.Select<int, long>("Orders", 2).Value + 1;
                        //and inserting id back into index 2
                        tran.Insert<int, long>("Orders", 2, order.Id);

                        //Inserting secondary index tblDateIndex
                        //Index will be complex and will let us search orders by creation DateTime
                        //We will store this index in nested table under index 3 of table Orders
                        key = order.udtCreated.To_8_bytes_array().Concat(order.Id.To_8_bytes_array_BigEndian());
                        //As a key we create composite key date+uniqueOrderIndex as Value reference to table with orders
                        //As a value we could use the same order (a bit redundancy for the speed) or even real reference for SelectDirect
                        tblDateIndex.Insert<byte[], long>(key, order.Id);


                        //Inserting secondary index for Search of type 3
                        //Key will start from CustomerId, then comes dateTime and then unique id of the order
                        key = order.CustomerId.To_8_bytes_array_BigEndian().ConcatMany(order.udtCreated.To_8_bytes_array(),order.Id.To_8_bytes_array_BigEndian());
                        tblCustomerAndDateIndex.Insert<byte[], long>(key, order.Id);
                    }

                    //Inserting or updating customer
                    tbl.Insert<long, Order>(order.Id, order);

                    //Commiting entry
                    tran.Commit();
                }                
            }
            catch (Exception)
            {

                throw;
            }
        }

        /// <summary>
        /// 
        /// </summary>
        /// <param name="from"></param>
        /// <param name="to"></param>
        void Test_GetOrdersByDateTime(DateTime from, DateTime to)
        {
            try
            {
                using (var tran = engine.GetTransaction())
                {
                    var tbl = tran.SelectTable<int>("Orders", 1, 0);
                    var tblDateIndex = tran.SelectTable<int>("Orders", 3, 0);

                    byte[] keyFrom = from.To_8_bytes_array().Concat(long.MinValue.To_8_bytes_array_BigEndian());
                    byte[] keyTo = to.To_8_bytes_array().Concat(long.MaxValue.To_8_bytes_array_BigEndian());

                    foreach(var row in tblDateIndex.SelectForwardFromTo<byte[],long>(keyFrom,true,keyTo,true))
                    {
                        var order = tbl.Select<long, Order>(row.Value);
                        if (order.Exists)
                            Console.WriteLine(order.Value.udtCreated.ToString("dd.MM.yyyy HH:mm:ss.fff") + " orderId: " + order.Value.Id);
                    }
                }
            }
            catch (Exception)
            {

                throw;
            }
        }


        void Test_GetOrdersByCustomerIdAndDateTime(long customerId, DateTime from, DateTime to)
        {
            try
            {
                using (var tran = engine.GetTransaction())
                {
                    var tbl = tran.SelectTable<int>("Orders", 1, 0);
                    var tblCustomerAndDateIndex = tran.SelectTable<int>("Orders", 4, 0);

                    byte[] keyFrom = customerId.To_8_bytes_array_BigEndian().ConcatMany(from.To_8_bytes_array(),long.MinValue.To_8_bytes_array_BigEndian());
                    byte[] keyTo = customerId.To_8_bytes_array_BigEndian().ConcatMany(to.To_8_bytes_array(),long.MaxValue.To_8_bytes_array_BigEndian());

                    foreach (var row in tblCustomerAndDateIndex.SelectForwardFromTo<byte[], long>(keyFrom, true, keyTo, true))
                    {
                        var order = tbl.Select<long, Order>(row.Value);
                        if (order.Exists)
                            Console.WriteLine(order.Value.udtCreated.ToString("dd.MM.yyyy HH:mm:ss.fff") + " orderId: " + order.Value.Id);
                    }
                }
            }
            catch (Exception)
            {

                throw;
            }
        }

    }


    public static class ProtobufSerializer
    {
        /// <summary>
        /// Deserializes protobuf object from byte[]
        /// </summary>
        /// <typeparam name="T"></typeparam>
        /// <param name="data"></param>
        /// <returns></returns>
        public static T DeserializeProtobuf<T>(this byte[] data)
        {
            T ret = default(T);

            using (System.IO.MemoryStream ms = new System.IO.MemoryStream(data))
            {

                ret = ProtoBuf.Serializer.Deserialize<T>(ms);
                ms.Close();
            }

            return ret;
        }

        /// <summary>
        /// Deserializes protobuf object from byte[]. Non-generic style.
        /// </summary>
        /// <param name="data"></param>
        /// <param name="T"></param>
        /// <returns></returns>
        public static object DeserializeProtobuf(byte[] data, Type T)
        {
            object ret = null;
            using (System.IO.MemoryStream ms = new System.IO.MemoryStream(data))
            {

                ret = ProtoBuf.Serializer.NonGeneric.Deserialize(T, ms);
                ms.Close();
            }

            return ret;
        }

        /// <summary>
        /// Serialize object using protobuf serializer
        /// </summary>
        /// <param name="data"></param>
        /// <returns></returns>
        public static byte[] SerializeProtobuf(this object data)
        {
            byte[] bt = null;
            using (System.IO.MemoryStream ms = new System.IO.MemoryStream())
            {
                ProtoBuf.Serializer.NonGeneric.Serialize(ms, data);
                bt = ms.ToArray();
                ms.Close();
            }

            return bt;
        }
    }
}

```