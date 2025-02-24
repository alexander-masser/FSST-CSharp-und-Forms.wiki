# Forms - Stoppuhr
`10.02.2025`

```cs
namespace Stoppuhr
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private DateTime startTime;
        bool isRunning = false;
        TimeSpan elapsedTime = TimeSpan.Zero;
        int lapCounter = 1;

        private string getTimeSpan()
        {
            TimeSpan span = elapsedTime + (DateTime.Now - startTime);
            return span.ToString(@"mm\:ss\.ff");
        }

        private void StartButton_Click(object sender, EventArgs e)
        {
            if (!isRunning)
            {
                startTime = DateTime.Now;
                timer.Start();
                isRunning = true;
            }
        }

        private void ZwischenzeitButton_Click(object sender, EventArgs e)
        {
            if (isRunning)
            {
                lapTimes.Text += "Lap " + lapCounter++ + ": " + getTimeSpan() + "\n";
                ZwischenzeitButton.Cursor = Cursors.Default;
            }
            else
                ZwischenzeitButton.Cursor = Cursors.No;
        }

        private void StopButton_Click(object sender, EventArgs e)
        {
            timer.Stop();
            elapsedTime += DateTime.Now - startTime;
            isRunning = false;
        }

        private void ResetButton_Click(object sender, EventArgs e)
        {
            elapsedTime = TimeSpan.Zero;
            timerLabel.Text = "00:00.00";
            isRunning = false;
        }

        private void tickUpdate(object sender, EventArgs e)
        {
            TimeSpan span = elapsedTime + (DateTime.Now - startTime);
            timerLabel.Text = getTimeSpan();

            ZwischenzeitButton.Enabled = isRunning;
        }
    }
}
```
