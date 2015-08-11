Sample:

public class Vm : ViewModelBase, IHasState
{
   public string Prop1 { get; set; }

   public string Prop2 { get; set; }

   #region Implementation of IHasState

   public void LoadState(IDataContext state)
   {
       Prop1 = state.GetData<string>("Prop1");
       Prop2 = state.GetData<string>("Prop2");
   }

   public void SaveState(IDataContext state)
   {            
       state.AddOrUpdate("Prop1", Prop1);
       state.AddOrUpdate("Prop2", Prop2);
   }

   #endregion
}